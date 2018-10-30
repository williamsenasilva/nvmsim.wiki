```
root@9426eed5dd02:/opt/sniper# make
Building for x86 (ia32)
[CXX   ] common/scripting/py_bbv.o
[CXX   ] common/scripting/py_config.o
[CXX   ] common/scripting/py_hooks.o
[CXX   ] common/scripting/py_dvfs.o
[CXX   ] common/scripting/py_stats.o
[CXX   ] common/scripting/hooks_py.o
[CXX   ] common/scripting/py_thread.o
[CXX   ] common/scripting/py_control.o
[CXX   ] common/scripting/py_mem.o
[CXX   ] common/sampling/sampling_manager.o
[CXX   ] common/sampling/sampling_algorithm.o
[CXX   ] common/sampling/sampling_provider.o
[CXX   ] common/sampling/periodic_sampling.o
[CXX   ] common/system/hooks_manager_init.o
[CXX   ] common/system/routine_tracer.o
[CXX   ] common/system/routine_tracer_print.o
[CXX   ] common/system/routine_tracer_ondemand.o
[CXX   ] common/system/hooks_manager.o
[CXX   ] common/system/memory_tracker.o
[CXX   ] common/system/sync_server.o
[CXX   ] common/system/barrier_sync_server.o
[CXX   ] common/system/inst_mode.o
[CXX   ] common/system/syscall_server.o
[CXX   ] common/system/thread_manager.o
[CXX   ] common/system/magic_server.o
[CXX   ] common/system/routine_tracer_funcstats.o
[CXX   ] common/system/dvfs_manager.o
[CXX   ] common/system/core_manager.o
[CXX   ] common/system/fastforward_performance_manager.o
[CXX   ] common/system/sim_thread_manager.o
[CXX   ] common/system/thread_stats_manager.o
[CXX   ] common/system/simulator.o
[CXX   ] common/system/pthread_emu.o
[CXX   ] common/system/sim_thread.o
[CXX   ] common/system/sync_client.o
[CXX   ] common/system/clock_skew_minimization_object.o
[CXX   ] common/system/core_thread.o
[CXX   ] common/system/barrier_sync_client.o
[CXX   ] common/system/magic_client.o
[CXX   ] common/performance_model/instruction.o
[CXX   ] common/performance_model/shmem_perf_model.o
[CXX   ] common/performance_model/dram_directory_perf_model_base.o
[CXX   ] common/performance_model/queue_model.o
[CXX   ] common/performance_model/dram_perf_model_normal.o
[CXX   ] common/performance_model/performance_model.o
[CXX   ] common/performance_model/hit_where.o
[CXX   ] common/performance_model/dram_perf_model_readwrite.o
[CXX   ] common/performance_model/dram_perf_model.o
[CXX   ] common/performance_model/queue_model_windowed_mg1.o
[CXX   ] common/performance_model/queue_model_basic.o
[CXX   ] common/performance_model/branch_predictor.o
[CXX   ] common/performance_model/dram_perf_model_constant.o
[CXX   ] common/performance_model/cache_perf_model.o
[CXX   ] common/performance_model/contention_model.o
[CXX   ] common/performance_model/dynamic_instruction.o
[CXX   ] common/performance_model/mmu_perf_model_base.o
[CXX   ] common/performance_model/queue_model_contention.o
[CXX   ] common/performance_model/queue_model_history_list.o
[CXX   ] common/performance_model/fastforward_performance_model.o
[CXX   ] common/performance_model/performance_models/micro_op_performance_model.o
[CXX   ] common/performance_model/performance_models/rob_performance_model.o
[CXX   ] common/performance_model/performance_models/rob_smt_performance_model.o
[CXX   ] common/performance_model/performance_models/interval_performance_model.o
[CXX   ] common/performance_model/performance_models/oneipc_performance_model.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_timer.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_contention_boom_v1.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_contention_nehalem.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/windows.o
[CXX   ] common/performance_model/performance_models/micro_op/dynamic_micro_op.o
[CXX   ] common/performance_model/performance_models/micro_op/micro_op.o
[CXX   ] common/performance_model/performance_models/micro_op/memory_dependencies.o
[CXX   ] common/performance_model/performance_models/micro_op/instruction_decoder_wlib.o
[CXX   ] common/performance_model/performance_models/micro_op/register_dependencies.o
[CXX   ] common/performance_model/performance_models/micro_op/instruction_decoder.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_contention_nehalem.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/smt_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_smt_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_contention_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/core_model_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/dynamic_micro_op_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/core_model_nehalem.o
[CXX   ] common/performance_model/performance_models/core_model/dynamic_micro_op_nehalem.o
[CXX   ] common/performance_model/performance_models/core_model/core_model.o
[CXX   ] common/performance_model/branch_predictors/one_bit_branch_predictor.o
[CXX   ] common/performance_model/branch_predictors/branch_predictor_return_value.o
[CXX   ] common/performance_model/branch_predictors/pentium_m_branch_predictor.o
[CXX   ] common/performance_model/instruction_tracers/loop_tracer.o
[CXX   ] common/performance_model/instruction_tracers/loop_profiler.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer_print.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer_fpstats.o
[CXX   ] common/fault_injection/fault_injection.o
[CXX   ] common/fault_injection/fault_injector_random.o
[CXX   ] common/transport/smtransport.o
[CXX   ] common/transport/transport.o
[CXX   ] common/scheduler/scheduler_pinned_base.o
[CXX   ] common/scheduler/scheduler_dynamic.o
[CXX   ] common/scheduler/scheduler.o
[CXX   ] common/scheduler/scheduler_sequential.o
[CXX   ] common/scheduler/scheduler_pinned.o
[CXX   ] common/scheduler/scheduler_static.o
[CXX   ] common/scheduler/scheduler_roaming.o
[CXX   ] common/scheduler/scheduler_big_small.o
[CXX   ] common/network/packet_type.o
[CXX   ] common/network/network_model_magic.o
[CXX   ] common/network/network.o
[CXX   ] common/network/network_model_emesh_hop_by_hop.o
[CXX   ] common/network/network_model.o
[CXX   ] common/network/network_model_bus.o
[CXX   ] common/network/network_model_emesh_hop_counter.o
[CXX   ] common/user/sync_api.o
[CXX   ] common/misc/fxsupport.o
[CXX   ] common/misc/bottlegraph.o
[CXX   ] common/misc/pthread_tls.o
[CXX   ] common/misc/locked_hash.o
[CXX   ] common/misc/basic_hash.o
[CXX   ] common/misc/cond.o
[CXX   ] common/misc/checksum.o
[CXX   ] common/misc/progress.o
[CXX   ] common/misc/timer.o
[CXX   ] common/misc/packetize.o
[CXX   ] common/misc/stats.o
[CXX   ] common/misc/barrier.o
[CXX   ] common/misc/memguard.o
[CXX   ] common/misc/config.o
[CXX   ] common/misc/utils.o
[CXX   ] common/misc/selock.o
[CXX   ] common/misc/handle_args.o
[CXX   ] common/misc/tags.o
[CXX   ] common/misc/pthread_thread.o
[CXX   ] common/misc/semaphore.o
[CXX   ] common/misc/circular_log.o
[CXX   ] common/misc/lockfree_hash.o
[CXX   ] common/misc/log.o
[CXX   ] common/misc/tls.o
[CXX   ] common/misc/syscall_strings.o
[CXX   ] common/misc/setlock.o
[CXX   ] common/misc/callstack.o
[CXX   ] common/misc/subsecond_time.o
[CXX   ] common/misc/spin_loop_detector.o
[CXX   ] common/misc/subsecond_time_c.o
[CXX   ] common/misc/pthread_lock.o
[CXX   ] common/misc/modulo_num.o
[CXX   ] common/misc/bit_vector.o
[CXX   ] common/misc/logmem.o
[CXX   ] common/trace_frontend/trace_thread.o
[CXX   ] common/trace_frontend/trace_manager.o
[CXX   ] common/core/core.o
[CXX   ] common/core/topology_info.o
[CXX   ] common/core/bbv_count.o
[CXX   ] common/core/thread.o
[CXX   ] common/core/syscall_model.o
[CXX   ] common/core/memory_subsystem/address_home_lookup.o
[CXX   ] common/core/memory_subsystem/memory_manager_base.o
[CXX   ] common/core/memory_subsystem/mem_component.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/memory_manager.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/nuca_cache.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_atd.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/simple_prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/ghb_prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/tlb.o
[CXX   ] common/core/memory_subsystem/fast_nehalem/memory_manager.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_perf.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_msg.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cntlr.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_req.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cache.o
[CXX   ] common/core/memory_subsystem/dram/dram_cache.o
[CXX   ] common/core/memory_subsystem/dram/dram_cntlr_interface.o
[CXX   ] common/core/memory_subsystem/cheetah/cheetah_manager.o
[CXX   ] common/core/memory_subsystem/cheetah/saclru.o
/opt/sniper/common/core/memory_subsystem/cheetah/saclru.cc: In member function 'void CheetahSACLRU::outpr_saclru(FILE*)':
/opt/sniper/common/core/memory_subsystem/cheetah/saclru.cc:79:54: warning: format '%ld' expects argument of type 'long int', but argument 3 has type 'uint64_t {aka long long unsigned int}' [-Wformat=]
   fprintf(fd, "Addresses processed: %ld\n", t_entries);
                                                      ^
[CXX   ] common/core/memory_subsystem/cheetah/util.o
[CXX   ] common/core/memory_subsystem/cheetah/cheetah_model.o
[CXX   ] common/core/memory_subsystem/directory_schemes/directory.o
[CXX   ] common/core/memory_subsystem/cache/cache_base.o
[CXX   ] common/core/memory_subsystem/cache/cache_set.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_nru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_srrip.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_nmru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_lru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_round_robin.o
[CXX   ] common/core/memory_subsystem/cache/cache.o
[CXX   ] common/core/memory_subsystem/cache/cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_plru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_random.o
[CXX   ] common/core/memory_subsystem/cache/pr_l2_cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/shared_cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_mru.o
[CXX   ] common/config/config_file.o
[CXX   ] common/config/section.o
[CXX   ] common/config/config.o
[CXX   ] common/config/key.o
[AR    ] lib/libcarbon_sim.a
[DEP   ] decoder_lib/x86_decoder.d
[DEP   ] decoder_lib/decoder.d
[DEP   ] decoder_lib/riscv_decoder.d
[CXX   ] decoder_lib/decoder.o
[CXX   ] decoder_lib/x86_decoder.o
[AR    ] decoder_lib/libdecoder.a
[DEP   ] sift/sift_writer.d
[DEP   ] sift/sift_utils.d
[DEP   ] sift/zfstream.d
[DEP   ] sift/sift_reader.d
[CXX   ] sift/sift_reader.o
[CXX   ] sift/zfstream.o
[CXX   ] sift/sift_utils.o
[CXX   ] sift/sift_writer.o
sift_writer.cc: In member function 'uint64_t Sift::Writer::va2pa_lookup(uint64_t)':
sift_writer.cc:888:41: warning: left shift count >= width of type [-Wshift-count-overflow]
    intptr_t pfn = pp & (((intptr_t)1 << 54) - 1);
                                         ^~
sift_writer.cc:889:26: warning: right shift count >= width of type [-Wshift-count-overflow]
    bool present = (pp >> 63) & 1;
                          ^~
[AR    ] sift/libsift.a
In file included from /opt/pin-2.14-71313-gcc.4.4.7-linux/source/include/pin/pin.H:41:0,
                 from recorder_control.h:5,
                 from emulation.cc:2:
/opt/pin-2.14-71313-gcc.4.4.7-linux/source/include/pin/compiler_version_check2.H:102:2: error: #error The C++ ABI of your compiler does not match the ABI of the pin kit.
 #error The C++ ABI of your compiler does not match the ABI of the pin kit.
  ^~~~~
/opt/pin-2.14-71313-gcc.4.4.7-linux/source/include/pin/compiler_version_check2.H:117:2: error: #error This kit requires gcc 3.4 or later
 #error This kit requires gcc 3.4 or later
  ^~~~~
makefile.rules:119: recipe for target 'obj-intel64/emulation.o' failed
make[2]: *** [obj-intel64/emulation.o] Error 1
Makefile:51: recipe for target 'recorder' failed
make[1]: *** [recorder] Error 2
Makefile:51: recipe for target '/opt/sniper/sift/libsift.a' failed
make: *** [/opt/sniper/sift/libsift.a] Error 2






















root@9426eed5dd02:/opt/sniper# make
Building for x86 (intel64)
[DOWNLO] Python intel64
[DEP   ] common/config/key.d
[DEP   ] common/config/config.d
[DEP   ] common/config/section.d
[DEP   ] common/config/config_file.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_mru.d
[DEP   ] common/core/memory_subsystem/cache/shared_cache_block_info.d
[DEP   ] common/core/memory_subsystem/cache/pr_l2_cache_block_info.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_random.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_plru.d
[DEP   ] common/core/memory_subsystem/cache/cache_block_info.d
[DEP   ] common/core/memory_subsystem/cache/cache.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_round_robin.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_lru.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_nmru.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_srrip.d
[DEP   ] common/core/memory_subsystem/cache/cache_set_nru.d
[DEP   ] common/core/memory_subsystem/cache/cache_set.d
[DEP   ] common/core/memory_subsystem/cache/cache_base.d
[DEP   ] common/core/memory_subsystem/directory_schemes/directory.d
[DEP   ] common/core/memory_subsystem/cheetah/cheetah_model.d
[DEP   ] common/core/memory_subsystem/cheetah/util.d
[DEP   ] common/core/memory_subsystem/cheetah/saclru.d
[DEP   ] common/core/memory_subsystem/cheetah/cheetah_manager.d
[DEP   ] common/core/memory_subsystem/dram/dram_cntlr_interface.d
[DEP   ] common/core/memory_subsystem/dram/dram_cache.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cache.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_req.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cntlr.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_msg.d
[DEP   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_perf.d
[DEP   ] common/core/memory_subsystem/fast_nehalem/memory_manager.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/tlb.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/ghb_prefetcher.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/simple_prefetcher.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_atd.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/nuca_cache.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/prefetcher.d
[DEP   ] common/core/memory_subsystem/parametric_dram_directory_msi/memory_manager.d
[DEP   ] common/core/memory_subsystem/mem_component.d
[DEP   ] common/core/memory_subsystem/memory_manager_base.d
[DEP   ] common/core/memory_subsystem/address_home_lookup.d
[DEP   ] common/core/syscall_model.d
[DEP   ] common/core/thread.d
[DEP   ] common/core/bbv_count.d
[DEP   ] common/core/topology_info.d
[DEP   ] common/core/core.d
[DEP   ] common/trace_frontend/trace_manager.d
[DEP   ] common/trace_frontend/trace_thread.d
[DEP   ] common/misc/semaphore.d
[DEP   ] common/misc/callstack.d
[DEP   ] common/misc/bit_vector.d
[DEP   ] common/misc/packetize.d
[DEP   ] common/misc/setlock.d
[DEP   ] common/misc/handle_args.d
[DEP   ] common/misc/log.d
[DEP   ] common/misc/modulo_num.d
[DEP   ] common/misc/pthread_lock.d
[DEP   ] common/misc/subsecond_time_c.d
[DEP   ] common/misc/spin_loop_detector.d
[DEP   ] common/misc/stats.d
[DEP   ] common/misc/subsecond_time.d
[DEP   ] common/misc/barrier.d
[DEP   ] common/misc/tags.d
[DEP   ] common/misc/syscall_strings.d
[DEP   ] common/misc/selock.d
[DEP   ] common/misc/timer.d
[DEP   ] common/misc/progress.d
[DEP   ] common/misc/checksum.d
[DEP   ] common/misc/fxsupport.d
[DEP   ] common/misc/pthread_thread.d
[DEP   ] common/misc/cond.d
[DEP   ] common/misc/basic_hash.d
[DEP   ] common/misc/circular_log.d
[DEP   ] common/misc/tls.d
[DEP   ] common/misc/locked_hash.d
[DEP   ] common/misc/config.d
[DEP   ] common/misc/logmem.d
[DEP   ] common/misc/utils.d
[DEP   ] common/misc/lockfree_hash.d
[DEP   ] common/misc/pthread_tls.d
[DEP   ] common/misc/memguard.d
[DEP   ] common/misc/bottlegraph.d
[DEP   ] common/user/sync_api.d
[DEP   ] common/network/network_model_emesh_hop_counter.d
[DEP   ] common/network/network_model_bus.d
[DEP   ] common/network/network_model.d
[DEP   ] common/network/network_model_emesh_hop_by_hop.d
[DEP   ] common/network/network.d
[DEP   ] common/network/network_model_magic.d
[DEP   ] common/network/packet_type.d
[DEP   ] common/scheduler/scheduler_big_small.d
[DEP   ] common/scheduler/scheduler_roaming.d
[DEP   ] common/scheduler/scheduler_static.d
[DEP   ] common/scheduler/scheduler_pinned.d
[DEP   ] common/scheduler/scheduler_sequential.d
[DEP   ] common/scheduler/scheduler.d
[DEP   ] common/scheduler/scheduler_dynamic.d
[DEP   ] common/scheduler/scheduler_pinned_base.d
[DEP   ] common/transport/transport.d
[DEP   ] common/transport/smtransport.d
[DEP   ] common/fault_injection/fault_injector_random.d
[DEP   ] common/fault_injection/fault_injection.d
[DEP   ] common/performance_model/instruction_tracers/instruction_tracer_fpstats.d
[DEP   ] common/performance_model/instruction_tracers/instruction_tracer_print.d
[DEP   ] common/performance_model/instruction_tracers/instruction_tracer.d
[DEP   ] common/performance_model/instruction_tracers/loop_profiler.d
[DEP   ] common/performance_model/instruction_tracers/loop_tracer.d
[DEP   ] common/performance_model/branch_predictors/pentium_m_branch_predictor.d
[DEP   ] common/performance_model/branch_predictors/branch_predictor_return_value.d
[DEP   ] common/performance_model/branch_predictors/one_bit_branch_predictor.d
[DEP   ] common/performance_model/performance_models/core_model/core_model.d
[DEP   ] common/performance_model/performance_models/core_model/dynamic_micro_op_nehalem.d
[DEP   ] common/performance_model/performance_models/core_model/core_model_nehalem.d
[DEP   ] common/performance_model/performance_models/core_model/dynamic_micro_op_boom_v1.d
[DEP   ] common/performance_model/performance_models/core_model/core_model_boom_v1.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_contention_boom_v1.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_smt_timer.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_timer.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/smt_timer.d
[DEP   ] common/performance_model/performance_models/rob_performance_model/rob_contention_nehalem.d
[DEP   ] common/performance_model/performance_models/micro_op/instruction_decoder.d
[DEP   ] common/performance_model/performance_models/micro_op/register_dependencies.d
[DEP   ] common/performance_model/performance_models/micro_op/instruction_decoder_wlib.d
[DEP   ] common/performance_model/performance_models/micro_op/memory_dependencies.d
[DEP   ] common/performance_model/performance_models/micro_op/micro_op.d
[DEP   ] common/performance_model/performance_models/micro_op/dynamic_micro_op.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/windows.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/interval_contention_nehalem.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/interval_contention_boom_v1.d
[DEP   ] common/performance_model/performance_models/interval_performance_model/interval_timer.d
[DEP   ] common/performance_model/performance_models/oneipc_performance_model.d
[DEP   ] common/performance_model/performance_models/interval_performance_model.d
[DEP   ] common/performance_model/performance_models/rob_smt_performance_model.d
[DEP   ] common/performance_model/performance_models/rob_performance_model.d
[DEP   ] common/performance_model/performance_models/micro_op_performance_model.d
[DEP   ] common/performance_model/fastforward_performance_model.d
[DEP   ] common/performance_model/queue_model_history_list.d
[DEP   ] common/performance_model/queue_model_contention.d
[DEP   ] common/performance_model/mmu_perf_model_base.d
[DEP   ] common/performance_model/dynamic_instruction.d
[DEP   ] common/performance_model/contention_model.d
[DEP   ] common/performance_model/cache_perf_model.d
[DEP   ] common/performance_model/dram_perf_model_constant.d
[DEP   ] common/performance_model/branch_predictor.d
[DEP   ] common/performance_model/queue_model_basic.d
[DEP   ] common/performance_model/queue_model_windowed_mg1.d
[DEP   ] common/performance_model/dram_perf_model.d
[DEP   ] common/performance_model/dram_perf_model_readwrite.d
[DEP   ] common/performance_model/hit_where.d
[DEP   ] common/performance_model/performance_model.d
[DEP   ] common/performance_model/dram_perf_model_normal.d
[DEP   ] common/performance_model/queue_model.d
[DEP   ] common/performance_model/dram_directory_perf_model_base.d
[DEP   ] common/performance_model/shmem_perf_model.d
[DEP   ] common/performance_model/instruction.d
[DEP   ] common/system/magic_client.d
[DEP   ] common/system/barrier_sync_client.d
[DEP   ] common/system/core_thread.d
[DEP   ] common/system/clock_skew_minimization_object.d
[DEP   ] common/system/sync_client.d
[DEP   ] common/system/sim_thread.d
[DEP   ] common/system/pthread_emu.d
[DEP   ] common/system/simulator.d
[DEP   ] common/system/thread_stats_manager.d
[DEP   ] common/system/sim_thread_manager.d
[DEP   ] common/system/fastforward_performance_manager.d
[DEP   ] common/system/core_manager.d
[DEP   ] common/system/dvfs_manager.d
[DEP   ] common/system/routine_tracer_funcstats.d
[DEP   ] common/system/magic_server.d
[DEP   ] common/system/thread_manager.d
[DEP   ] common/system/syscall_server.d
[DEP   ] common/system/inst_mode.d
[DEP   ] common/system/barrier_sync_server.d
[DEP   ] common/system/sync_server.d
[DEP   ] common/system/memory_tracker.d
[DEP   ] common/system/hooks_manager.d
[DEP   ] common/system/routine_tracer_ondemand.d
[DEP   ] common/system/routine_tracer_print.d
[DEP   ] common/system/routine_tracer.d
[DEP   ] common/system/hooks_manager_init.d
[DEP   ] common/sampling/periodic_sampling.d
[DEP   ] common/sampling/sampling_provider.d
[DEP   ] common/sampling/sampling_algorithm.d
[DEP   ] common/sampling/sampling_manager.d
[DEP   ] common/scripting/py_mem.d
[DEP   ] common/scripting/py_control.d
[DEP   ] common/scripting/py_thread.d
[DEP   ] common/scripting/hooks_py.d
[DEP   ] common/scripting/py_stats.d
[DEP   ] common/scripting/py_dvfs.d
[DEP   ] common/scripting/py_hooks.d
[DEP   ] common/scripting/py_config.d
[DEP   ] common/scripting/py_bbv.d
[CXX   ] common/scripting/py_bbv.o
[CXX   ] common/scripting/py_config.o
[CXX   ] common/scripting/py_hooks.o
[CXX   ] common/scripting/py_dvfs.o
[CXX   ] common/scripting/py_stats.o
[CXX   ] common/scripting/hooks_py.o
[CXX   ] common/scripting/py_thread.o
[CXX   ] common/scripting/py_control.o
[CXX   ] common/scripting/py_mem.o
[CXX   ] common/sampling/sampling_manager.o
[CXX   ] common/sampling/sampling_algorithm.o
[CXX   ] common/sampling/sampling_provider.o
[CXX   ] common/sampling/periodic_sampling.o
[CXX   ] common/system/hooks_manager_init.o
[CXX   ] common/system/routine_tracer.o
[CXX   ] common/system/routine_tracer_print.o
[CXX   ] common/system/routine_tracer_ondemand.o
[CXX   ] common/system/hooks_manager.o
[CXX   ] common/system/memory_tracker.o
[CXX   ] common/system/sync_server.o
[CXX   ] common/system/barrier_sync_server.o
[CXX   ] common/system/inst_mode.o
[CXX   ] common/system/syscall_server.o
[CXX   ] common/system/thread_manager.o
[CXX   ] common/system/magic_server.o
[CXX   ] common/system/routine_tracer_funcstats.o
[CXX   ] common/system/dvfs_manager.o
[CXX   ] common/system/core_manager.o
[CXX   ] common/system/fastforward_performance_manager.o
[CXX   ] common/system/sim_thread_manager.o
[CXX   ] common/system/thread_stats_manager.o
[CXX   ] common/system/simulator.o
[CXX   ] common/system/pthread_emu.o
[CXX   ] common/system/sim_thread.o
[CXX   ] common/system/sync_client.o
[CXX   ] common/system/clock_skew_minimization_object.o
[CXX   ] common/system/core_thread.o
[CXX   ] common/system/barrier_sync_client.o
[CXX   ] common/system/magic_client.o
[CXX   ] common/performance_model/instruction.o
[CXX   ] common/performance_model/shmem_perf_model.o
[CXX   ] common/performance_model/dram_directory_perf_model_base.o
[CXX   ] common/performance_model/queue_model.o
[CXX   ] common/performance_model/dram_perf_model_normal.o
[CXX   ] common/performance_model/performance_model.o
[CXX   ] common/performance_model/hit_where.o
[CXX   ] common/performance_model/dram_perf_model_readwrite.o
[CXX   ] common/performance_model/dram_perf_model.o
[CXX   ] common/performance_model/queue_model_windowed_mg1.o
[CXX   ] common/performance_model/queue_model_basic.o
[CXX   ] common/performance_model/branch_predictor.o
[CXX   ] common/performance_model/dram_perf_model_constant.o
[CXX   ] common/performance_model/cache_perf_model.o
[CXX   ] common/performance_model/contention_model.o
[CXX   ] common/performance_model/dynamic_instruction.o
[CXX   ] common/performance_model/mmu_perf_model_base.o
[CXX   ] common/performance_model/queue_model_contention.o
[CXX   ] common/performance_model/queue_model_history_list.o
[CXX   ] common/performance_model/fastforward_performance_model.o
[CXX   ] common/performance_model/performance_models/micro_op_performance_model.o
[CXX   ] common/performance_model/performance_models/rob_performance_model.o
[CXX   ] common/performance_model/performance_models/rob_smt_performance_model.o
[CXX   ] common/performance_model/performance_models/interval_performance_model.o
[CXX   ] common/performance_model/performance_models/oneipc_performance_model.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_timer.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_contention_boom_v1.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/interval_contention_nehalem.o
[CXX   ] common/performance_model/performance_models/interval_performance_model/windows.o
[CXX   ] common/performance_model/performance_models/micro_op/dynamic_micro_op.o
[CXX   ] common/performance_model/performance_models/micro_op/micro_op.o
[CXX   ] common/performance_model/performance_models/micro_op/memory_dependencies.o
[CXX   ] common/performance_model/performance_models/micro_op/instruction_decoder_wlib.o
[CXX   ] common/performance_model/performance_models/micro_op/register_dependencies.o
[CXX   ] common/performance_model/performance_models/micro_op/instruction_decoder.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_contention_nehalem.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/smt_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_smt_timer.o
[CXX   ] common/performance_model/performance_models/rob_performance_model/rob_contention_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/core_model_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/dynamic_micro_op_boom_v1.o
[CXX   ] common/performance_model/performance_models/core_model/core_model_nehalem.o
[CXX   ] common/performance_model/performance_models/core_model/dynamic_micro_op_nehalem.o
[CXX   ] common/performance_model/performance_models/core_model/core_model.o
[CXX   ] common/performance_model/branch_predictors/one_bit_branch_predictor.o
[CXX   ] common/performance_model/branch_predictors/branch_predictor_return_value.o
[CXX   ] common/performance_model/branch_predictors/pentium_m_branch_predictor.o
[CXX   ] common/performance_model/instruction_tracers/loop_tracer.o
[CXX   ] common/performance_model/instruction_tracers/loop_profiler.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer_print.o
[CXX   ] common/performance_model/instruction_tracers/instruction_tracer_fpstats.o
[CXX   ] common/fault_injection/fault_injection.o
[CXX   ] common/fault_injection/fault_injector_random.o
[CXX   ] common/transport/smtransport.o
[CXX   ] common/transport/transport.o
[CXX   ] common/scheduler/scheduler_pinned_base.o
[CXX   ] common/scheduler/scheduler_dynamic.o
[CXX   ] common/scheduler/scheduler.o
[CXX   ] common/scheduler/scheduler_sequential.o
[CXX   ] common/scheduler/scheduler_pinned.o
[CXX   ] common/scheduler/scheduler_static.o
[CXX   ] common/scheduler/scheduler_roaming.o
[CXX   ] common/scheduler/scheduler_big_small.o
[CXX   ] common/network/packet_type.o
[CXX   ] common/network/network_model_magic.o
[CXX   ] common/network/network.o
[CXX   ] common/network/network_model_emesh_hop_by_hop.o
[CXX   ] common/network/network_model.o
[CXX   ] common/network/network_model_bus.o
[CXX   ] common/network/network_model_emesh_hop_counter.o
[CXX   ] common/user/sync_api.o
[CXX   ] common/misc/fxsupport.o
[CXX   ] common/misc/bottlegraph.o
[CXX   ] common/misc/pthread_tls.o
[CXX   ] common/misc/locked_hash.o
[CXX   ] common/misc/basic_hash.o
[CXX   ] common/misc/cond.o
[CXX   ] common/misc/checksum.o
[CXX   ] common/misc/progress.o
[CXX   ] common/misc/timer.o
[CXX   ] common/misc/packetize.o
[CXX   ] common/misc/stats.o
[CXX   ] common/misc/barrier.o
[CXX   ] common/misc/memguard.o
[CXX   ] common/misc/config.o
[CXX   ] common/misc/utils.o
[CXX   ] common/misc/selock.o
[CXX   ] common/misc/handle_args.o
[CXX   ] common/misc/tags.o
[CXX   ] common/misc/pthread_thread.o
[CXX   ] common/misc/semaphore.o
[CXX   ] common/misc/circular_log.o
[CXX   ] common/misc/lockfree_hash.o
[CXX   ] common/misc/log.o
[CXX   ] common/misc/tls.o
[CXX   ] common/misc/syscall_strings.o
[CXX   ] common/misc/setlock.o
[CXX   ] common/misc/callstack.o
[CXX   ] common/misc/subsecond_time.o
[CXX   ] common/misc/spin_loop_detector.o
[CXX   ] common/misc/subsecond_time_c.o
[CXX   ] common/misc/pthread_lock.o
[CXX   ] common/misc/modulo_num.o
[CXX   ] common/misc/bit_vector.o
[CXX   ] common/misc/logmem.o
[CXX   ] common/trace_frontend/trace_thread.o
[CXX   ] common/trace_frontend/trace_manager.o
[CXX   ] common/core/core.o
[CXX   ] common/core/topology_info.o
[CXX   ] common/core/bbv_count.o
[CXX   ] common/core/thread.o
[CXX   ] common/core/syscall_model.o
[CXX   ] common/core/memory_subsystem/address_home_lookup.o
[CXX   ] common/core/memory_subsystem/memory_manager_base.o
[CXX   ] common/core/memory_subsystem/mem_component.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/memory_manager.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/nuca_cache.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_atd.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/simple_prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/ghb_prefetcher.o
[CXX   ] common/core/memory_subsystem/parametric_dram_directory_msi/tlb.o
[CXX   ] common/core/memory_subsystem/fast_nehalem/memory_manager.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_perf.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_msg.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cntlr.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/shmem_req.o
[CXX   ] common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_directory_cache.o
[CXX   ] common/core/memory_subsystem/dram/dram_cache.o
[CXX   ] common/core/memory_subsystem/dram/dram_cntlr_interface.o
[CXX   ] common/core/memory_subsystem/cheetah/cheetah_manager.o
[CXX   ] common/core/memory_subsystem/cheetah/saclru.o
[CXX   ] common/core/memory_subsystem/cheetah/util.o
[CXX   ] common/core/memory_subsystem/cheetah/cheetah_model.o
[CXX   ] common/core/memory_subsystem/directory_schemes/directory.o
[CXX   ] common/core/memory_subsystem/cache/cache_base.o
[CXX   ] common/core/memory_subsystem/cache/cache_set.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_nru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_srrip.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_nmru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_lru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_round_robin.o
[CXX   ] common/core/memory_subsystem/cache/cache.o
[CXX   ] common/core/memory_subsystem/cache/cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_plru.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_random.o
[CXX   ] common/core/memory_subsystem/cache/pr_l2_cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/shared_cache_block_info.o
[CXX   ] common/core/memory_subsystem/cache/cache_set_mru.o
[CXX   ] common/config/config_file.o
[CXX   ] common/config/section.o
[CXX   ] common/config/config.o
[CXX   ] common/config/key.o
[AR    ] lib/libcarbon_sim.a
[DEP   ] decoder_lib/x86_decoder.d
[DEP   ] decoder_lib/decoder.d
[DEP   ] decoder_lib/riscv_decoder.d
[DEP   ] sift/sift_writer.d
[DEP   ] sift/sift_utils.d
[DEP   ] sift/zfstream.d
[DEP   ] sift/sift_reader.d
[CXX   ] sift/sift_reader.o
[CXX   ] sift/zfstream.o
[CXX   ] sift/sift_utils.o
[CXX   ] sift/sift_writer.o
[AR    ] sift/libsift.a
In file included from /opt/pin-2.14-71313-gcc.4.4.7-linux/source/include/pin/pin.H:41:0,
                 from recorder_control.h:5,
                 from emulation.cc:2:
/opt/pin-2.14-71313-gcc.4.4.7-linux/source/include/pin/compiler_version_check2.H:102:2: error: #error The C++ ABI of your compiler does not match the ABI of the pin kit.
 #error The C++ ABI of your compiler does not match the ABI of the pin kit.
  ^~~~~
/opt/pin-2.14-71313-gcc.4.4.7-linux/source/include/pin/compiler_version_check2.H:117:2: error: #error This kit requires gcc 3.4 or later
 #error This kit requires gcc 3.4 or later
  ^~~~~
makefile.rules:119: recipe for target 'obj-intel64/emulation.o' failed
make[2]: *** [obj-intel64/emulation.o] Error 1
Makefile:51: recipe for target 'recorder' failed
make[1]: *** [recorder] Error 2
Makefile:51: recipe for target '/opt/sniper/sift/libsift.a' failed
make: *** [/opt/sniper/sift/libsift.a] Error 2
```