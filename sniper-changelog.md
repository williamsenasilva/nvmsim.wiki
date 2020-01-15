## Adicionado

#### sniper-7.2/common/performance_model/dram_perf_model_nvm.h
Definição da nova classe NVM
```cpp
#ifndef __DRAM_PERF_MODEL_NVM_H__
#define __DRAM_PERF_MODEL_NVM_H__

#include "dram_perf_model.h"
#include "queue_model.h"
#include "fixed_types.h"
#include "subsecond_time.h"
#include "dram_cntlr_interface.h"
#include <fstream>

class DramPerfModelNVM : public DramPerfModel
{
private:
    QueueModel* m_queue_model;
    SubsecondTime m_dram_access_cost;
    ComponentBandwidth m_dram_bandwidth;
    SubsecondTime m_total_queueing_delay;
    SubsecondTime m_total_access_latency;
    std::ifstream trace;
    std::string traceFile;
    std::string fifofile;
public:
    DramPerfModelNVM(core_id_t core_id, UInt32 cache_block_size);
    ~DramPerfModelNVM();
    SubsecondTime getAccessLatency(SubsecondTime pkt_time, UInt64 pkt_size, core_id_t requester, IntPtr address, DramCntlrInterface::access_t access_type, ShmemPerf *perf);
};

#endif /* __DRAM_PERF_MODEL_NVM_H__ */
```

#### sniper-7.2/common/performance_model/dram_perf_model_nvm.cc
Implementação da nova classe NVM
```cpp
#include "dram_perf_model_nvm.h"
#include "simulator.h"
#include "config.h"
#include "config.hpp"
#include "stats.h"
#include "shmem_perf.h"

#include <fcntl.h> 
#include <sys/stat.h> 
#include <sys/types.h> 
#include <unistd.h> 

#define MAX 80
#define PORT 2000

DramPerfModelNVM::DramPerfModelNVM(core_id_t core_id, UInt32 cache_block_size) :
        DramPerfModel(core_id, cache_block_size),
        m_queue_model(NULL),
        m_dram_bandwidth(8 * Sim()->getCfg()->getFloat("perf_model/dram/per_controller_bandwidth")), // Convert bytes to bits
        m_total_queueing_delay(SubsecondTime::Zero()),
        m_total_access_latency(SubsecondTime::Zero())
{

   fifofile = "/mnt/shared/nvmsim-fifofile";
   mkfifo(fifofile.c_str(), 0666);

   m_dram_access_cost = SubsecondTime::FS() * static_cast<uint64_t>(TimeConverter<float>::NStoFS(Sim()->getCfg()->getFloat("perf_model/dram/latency"))); // Operate in fs for higher precision before converting to uint64_t/SubsecondTime

   if (Sim()->getCfg()->getBool("perf_model/dram/queue_model/enabled"))
   {
      m_queue_model = QueueModel::create("dram-queue", core_id, Sim()->getCfg()->getString("perf_model/dram/queue_model/type"), m_dram_bandwidth.getRoundedLatency(8 * cache_block_size)); // bytes to bits
   }

   registerStatsMetric("dram", core_id, "total-access-latency", &m_total_access_latency);
   registerStatsMetric("dram", core_id, "total-queueing-delay", &m_total_queueing_delay);
}


DramPerfModelNVM::~DramPerfModelNVM()
{
   if (m_queue_model)
   {
      delete m_queue_model;
      m_queue_model = NULL;
   }
}

SubsecondTime DramPerfModelNVM::getAccessLatency(SubsecondTime pkt_time, UInt64 pkt_size, core_id_t requester, IntPtr address, DramCntlrInterface::access_t access_type, ShmemPerf *perf)
{
   // pkt_size is in 'Bytes'
   // m_dram_bandwidth is in 'Bits per clock cycle'
   if ((!m_enabled) || (requester >= (core_id_t) Config::getSingleton()->getApplicationCores()))
   {
      return SubsecondTime::Zero();
   }

   SubsecondTime processing_time = m_dram_bandwidth.getRoundedLatency(8 * pkt_size); // bytes to bits

   // Compute Queue Delay
   SubsecondTime queue_delay;
   if (m_queue_model)
   {
      queue_delay = m_queue_model->computeQueueDelay(pkt_time, processing_time, requester);
   }
   else
   {
      queue_delay = SubsecondTime::Zero();
   }

   if(access_type == 0 || access_type == 1)
   {
      int fd, response;
      fd = open(fifofile.c_str(), O_WRONLY);
      if(fd != -1)
      {
         
         std::string message_to_nvmain;
         std::string message_from_nvmain;
         std::ostringstream ss_m_num_accesses;
         std::ostringstream ss_address;
         std::ostringstream ss_requester;
         ss_m_num_accesses << m_num_accesses;
         ss_address << (void const *) address;
         ss_requester << requester;
         message_to_nvmain = "";
         message_to_nvmain += ss_m_num_accesses.str();
         message_to_nvmain += " ";
         message_to_nvmain += access_type == 0 ? 'R' : 'W';
         message_to_nvmain += " ";
         message_to_nvmain += ss_address.str();
         message_to_nvmain += " ";
         message_to_nvmain += "edfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefaedfecefa";
         message_to_nvmain += " ";
         message_to_nvmain += ss_requester.str();
         message_to_nvmain += "\n";

         response = write(fd, message_to_nvmain.c_str(), message_to_nvmain.length()); 
         if(!response)
         {
         }
         close(fd); 
         
         fd = open(fifofile.c_str(), O_RDONLY);
         if(fd != -1)
         {
            
            char buffer[10];
            response = read(fd, buffer, 10);
            if(response)
            {
               message_from_nvmain = "";
               int index = 0;
               while (buffer[ index ] != '\n')
                  message_from_nvmain += buffer[ index++ ];
            }
            close(fd); 
         }
      }
   }

   SubsecondTime access_latency = queue_delay + processing_time + m_dram_access_cost;
   
   perf->updateTime(pkt_time);
   perf->updateTime(pkt_time + queue_delay, ShmemPerf::DRAM_QUEUE);
   perf->updateTime(pkt_time + queue_delay + processing_time, ShmemPerf::DRAM_BUS);
   perf->updateTime(pkt_time + queue_delay + processing_time + m_dram_access_cost, ShmemPerf::DRAM_DEVICE);

   // Update Memory Counters
   m_num_accesses++;
   m_total_access_latency += access_latency;
   m_total_queueing_delay += queue_delay;

   return access_latency;
}
```

## Modificado

#### sniper-7.2/common/performance_model/dram_perf_model.cc
Para incluir memória NVM de **dram_perf_model_nvm.h**. Foram adicionado os trechos abaixo
```cpp
   ...
   #include "dram_perf_model_nvm.h"
   ...
   else if (type == "nvm")
   {
       return new DramPerfModelNVM(core_id, cache_block_size);
   }
   ...
```