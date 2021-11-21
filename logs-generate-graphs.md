```log
(nvmsim) [william@blade nvmsim]$ python tools/generate-graph.py /home/william/workspace/wss/ufabc/nvmsim/doc/logs/simulations
BENCHMARK: astar | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 32675484300 | latency: 65.75 | file: simulation-1/473.astar/instance-1-2D_DRAM_example.config-test-1-2021-05-20-04h07m35s/sim.out
│     ├── time: 32793320200 | latency: 66.51 | file: simulation-1/473.astar/instance-11-2D_DRAM_example.config-test-1-2021-05-20-04h03m47s/sim.out
│     ├── time: 32493866900 | latency: 66.28 | file: simulation-1/473.astar/instance-16-2D_DRAM_example.config-test-1-2021-05-20-04h08m55s/sim.out
│     ├── time: 32552492200 | latency: 65.69 | file: simulation-1/473.astar/instance-21-2D_DRAM_example.config-test-1-2021-05-20-04h01m52s/sim.out
│     ├── time: 32684715200 | latency: 67.07 | file: simulation-1/473.astar/instance-6-2D_DRAM_example.config-test-1-2021-05-20-04h01m58s/sim.out
│     ├── time: 32504781600 | latency: 66.31 | file: simulation-2/473.astar/instance-1-2D_DRAM_example.config-test-1-2021-09-03-12h40m09s/sim.out
│     ├── time: 32545795500 | latency: 66.42 | file: simulation-2/473.astar/instance-11-2D_DRAM_example.config-test-1-2021-09-03-12h44m07s/sim.out
│     ├── time: 32529836400 | latency: 66.67 | file: simulation-2/473.astar/instance-16-2D_DRAM_example.config-test-1-2021-09-03-12h41m23s/sim.out
│     ├── time: 32632689800 | latency: 66.51 | file: simulation-2/473.astar/instance-21-2D_DRAM_example.config-test-1-2021-09-03-12h44m35s/sim.out
│     └── time: 32653990500 | latency: 66.64 | file: simulation-2/473.astar/instance-6-2D_DRAM_example.config-test-1-2021-09-03-12h44m44s/sim.out
│
├──── TIME
│     ├── list: [32675484300, 32793320200, 32493866900, 32552492200, 32684715200, 32504781600, 32545795500, 32529836400, 32632689800, 32653990500]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 32606697260.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [65.75, 66.51, 66.28, 65.69, 67.07, 66.31, 66.42, 66.67, 66.51, 66.64]
      ├── mean: 66.39
      └── err : 0.49

BENCHMARK: astar | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 34516976800 | latency: 75.15 | file: simulation-1/473.astar/instance-2-3D_DRAM_example.config-test-1-2021-05-20-04h07m53s/sim.out
│     ├── time: 34661450500 | latency: 76.30 | file: simulation-1/473.astar/instance-12-3D_DRAM_example.config-test-1-2021-05-20-04h02m18s/sim.out
│     ├── time: 34336842200 | latency: 74.59 | file: simulation-1/473.astar/instance-17-3D_DRAM_example.config-test-1-2021-05-20-04h08m47s/sim.out
│     ├── time: 34287336400 | latency: 74.30 | file: simulation-1/473.astar/instance-22-3D_DRAM_example.config-test-1-2021-05-20-04h01m44s/sim.out
│     ├── time: 34384961500 | latency: 75.41 | file: simulation-1/473.astar/instance-7-3D_DRAM_example.config-test-1-2021-05-20-04h09m46s/sim.out
│     ├── time: 34113630400 | latency: 74.63 | file: simulation-2/473.astar/instance-2-3D_DRAM_example.config-test-1-2021-09-03-12h44m50s/sim.out
│     ├── time: 34245868600 | latency: 73.86 | file: simulation-2/473.astar/instance-12-3D_DRAM_example.config-test-1-2021-09-03-12h43m25s/sim.out
│     ├── time: 34547889600 | latency: 76.91 | file: simulation-2/473.astar/instance-17-3D_DRAM_example.config-test-1-2021-09-03-12h40m05s/sim.out
│     ├── time: 34522598300 | latency: 75.80 | file: simulation-2/473.astar/instance-22-3D_DRAM_example.config-test-1-2021-09-03-12h44m16s/sim.out
│     └── time: 34769286300 | latency: 76.80 | file: simulation-2/473.astar/instance-7-3D_DRAM_example.config-test-1-2021-09-03-12h44m59s/sim.out
│
├──── TIME
│     ├── list: [34516976800, 34661450500, 34336842200, 34287336400, 34384961500, 34113630400, 34245868600, 34547889600, 34522598300, 34769286300]
│     ├── norm: [1.0563570070788515, 1.0569667934996103, 1.0567176355363233, 1.053293744434105, 1.0520196149666925, 1.0494957578795114, 1.052236335719617, 1.0620369919843802, 1.0579145792633986, 1.0647790903228198]
│     ├── mean: 34438684060.0
│     └── err : 0.005520845971122901
│
└──── LATENCY
      ├── list: [75.15, 76.3, 74.59, 74.3, 75.41, 74.63, 73.86, 76.91, 75.8, 76.8]
      ├── mean: 75.37
      └── err : 1.24

BENCHMARK: astar | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 102096452200 | latency: 404.30 | file: simulation-1/473.astar/instance-13-PCM_MLC_example.config-test-1-2021-05-20-04h37m05s/sim.out
│     ├── time: 101961235200 | latency: 406.19 | file: simulation-1/473.astar/instance-18-PCM_MLC_example.config-test-1-2021-05-20-04h29m23s/sim.out
│     ├── time: 102130332000 | latency: 406.15 | file: simulation-1/473.astar/instance-23-PCM_MLC_example.config-test-1-2021-05-20-04h37m02s/sim.out
│     ├── time: 100790212500 | latency: 404.17 | file: simulation-1/473.astar/instance-3-PCM_MLC_example.config-test-1-2021-05-20-04h29m22s/sim.out
│     ├── time: 101870525800 | latency: 404.57 | file: simulation-1/473.astar/instance-8-PCM_MLC_example.config-test-1-2021-05-20-04h38m38s/sim.out
│     ├── time: 102171486700 | latency: 405.13 | file: simulation-2/473.astar/instance-13-PCM_MLC_example.config-test-1-2021-09-03-13h13m55s/sim.out
│     ├── time: 101222506900 | latency: 402.20 | file: simulation-2/473.astar/instance-18-PCM_MLC_example.config-test-1-2021-09-03-13h12m41s/sim.out
│     ├── time: 101773961900 | latency: 405.15 | file: simulation-2/473.astar/instance-23-PCM_MLC_example.config-test-1-2021-09-03-13h13m28s/sim.out
│     ├── time: 103300659500 | latency: 403.99 | file: simulation-2/473.astar/instance-3-PCM_MLC_example.config-test-1-2021-09-03-13h15m31s/sim.out
│     └── time: 102854812900 | latency: 403.35 | file: simulation-2/473.astar/instance-8-PCM_MLC_example.config-test-1-2021-09-03-13h04m15s/sim.out
│
├──── TIME
│     ├── list: [102096452200, 101961235200, 102130332000, 100790212500, 101870525800, 102171486700, 101222506900, 101773961900, 103300659500, 102854812900]
│     ├── norm: [3.12455819361796, 3.1092074415813498, 3.143064884038163, 3.096236438081383, 3.116763452783581, 3.1432755942590305, 3.1101561767018415, 3.1286342989416327, 3.1655576090451483, 3.1498390035974317]
│     ├── mean: 102017218560.0
│     └── err : 0.025225402017461374
│
└──── LATENCY
      ├── list: [404.3, 406.19, 406.15, 404.17, 404.57, 405.13, 402.2, 405.15, 403.99, 403.35]
      ├── mean: 404.52
      └── err : 1.43

BENCHMARK: astar | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 27127414000 | latency: 39.24 | file: simulation-1/473.astar/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h57m03s/sim.out
│     ├── time: 27162193500 | latency: 39.07 | file: simulation-1/473.astar/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-04h05m43s/sim.out
│     ├── time: 27153563500 | latency: 39.63 | file: simulation-1/473.astar/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h56m51s/sim.out
│     ├── time: 27022280100 | latency: 39.23 | file: simulation-1/473.astar/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h58m38s/sim.out
│     ├── time: 27161603600 | latency: 39.12 | file: simulation-1/473.astar/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-04h03m48s/sim.out
│     ├── time: 27198520200 | latency: 39.68 | file: simulation-2/473.astar/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h36m41s/sim.out
│     ├── time: 27120283800 | latency: 39.32 | file: simulation-2/473.astar/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h37m32s/sim.out
│     ├── time: 27069863800 | latency: 39.08 | file: simulation-2/473.astar/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h36m14s/sim.out
│     ├── time: 27187040600 | latency: 39.56 | file: simulation-2/473.astar/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h36m57s/sim.out
│     └── time: 27087757500 | latency: 39.35 | file: simulation-2/473.astar/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h40m47s/sim.out
│
├──── TIME
│     ├── list: [27127414000, 27162193500, 27153563500, 27022280100, 27161603600, 27198520200, 27120283800, 27069863800, 27187040600, 27087757500]
│     ├── norm: [0.8302069450887986, 0.8282843376133655, 0.8356519580622767, 0.8301140181211686, 0.8310185184052025, 0.8367544361534797, 0.833296079673333, 0.8321549320795232, 0.8331228828093723, 0.8295389655362336]
│     ├── mean: 27129052060.0
│     └── err : 0.003188418937890347
│
└──── LATENCY
      ├── list: [39.24, 39.07, 39.63, 39.23, 39.12, 39.68, 39.32, 39.08, 39.56, 39.35]
      ├── mean: 39.33
      └── err : 0.26

BENCHMARK: astar | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 29204729600 | latency: 49.17 | file: simulation-1/473.astar/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h57m22s/sim.out
│     ├── time: 29355330500 | latency: 50.24 | file: simulation-1/473.astar/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-20-04h04m04s/sim.out
│     ├── time: 29367315800 | latency: 50.56 | file: simulation-1/473.astar/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-20-04h04m56s/sim.out
│     ├── time: 29577342100 | latency: 49.72 | file: simulation-1/473.astar/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-20-04h05m11s/sim.out
│     ├── time: 29319897900 | latency: 49.77 | file: simulation-1/473.astar/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h58m12s/sim.out
│     ├── time: 29302124900 | latency: 50.02 | file: simulation-2/473.astar/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h37m54s/sim.out
│     ├── time: 29624275500 | latency: 50.13 | file: simulation-2/473.astar/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h37m58s/sim.out
│     ├── time: 29199496800 | latency: 49.75 | file: simulation-2/473.astar/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h37m55s/sim.out
│     ├── time: 29386124100 | latency: 50.72 | file: simulation-2/473.astar/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h40m49s/sim.out
│     └── time: 29133003700 | latency: 49.69 | file: simulation-2/473.astar/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h38m28s/sim.out
│
├──── TIME
│     ├── list: [29204729600, 29355330500, 29367315800, 29577342100, 29319897900, 29302124900, 29624275500, 29199496800, 29386124100, 29133003700]
│     ├── norm: [0.8937810785561945, 0.8951618903169188, 0.903780269993043, 0.9086045368901126, 0.8970522680277171, 0.9014712130845389, 0.9102335661145539, 0.8976219997220767, 0.9005118572848997, 0.8921728479096606]
│     ├── mean: 29346964090.0
│     └── err : 0.0071526855035101145
│
└──── LATENCY
      ├── list: [49.17, 50.24, 50.56, 49.72, 49.77, 50.02, 50.13, 49.75, 50.72, 49.69]
      ├── mean: 49.98
      └── err : 0.54

BENCHMARK: gamess | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 18226900 | latency: 56.00 | file: simulation-1/416.gamess/instance-21-2D_DRAM_example.config-test-1-2021-05-30-05h31m24s/sim.out
│     ├── time: 18294700 | latency: 57.00 | file: simulation-1/416.gamess/instance-1-2D_DRAM_example.config-test-1-2021-05-30-05h47m49s/sim.out
│     ├── time: 18214400 | latency: 57.00 | file: simulation-1/416.gamess/instance-11-2D_DRAM_example.config-test-1-2021-05-30-00h33m56s/sim.out
│     ├── time: 18260500 | latency: 57.00 | file: simulation-1/416.gamess/instance-16-2D_DRAM_example.config-test-1-2021-05-31-07h52m18s/sim.out
│     ├── time: 18257100 | latency: 57.00 | file: simulation-1/416.gamess/instance-6-2D_DRAM_example.config-test-1-2021-05-30-20h26m54s/sim.out
│     ├── time: 18221900 | latency: 56.00 | file: simulation-2/416.gamess/instance-21-2D_DRAM_example.config-test-1-2021-09-29-03h25m12s/sim.out
│     ├── time: 18181000 | latency: 55.00 | file: simulation-2/416.gamess/instance-1-2D_DRAM_example.config-test-1-2021-09-29-08h25m31s/sim.out
│     ├── time: 18199200 | latency: 56.00 | file: simulation-2/416.gamess/instance-11-2D_DRAM_example.config-test-1-2021-09-29-06h11m09s/sim.out
│     ├── time: 18238100 | latency: 56.00 | file: simulation-2/416.gamess/instance-16-2D_DRAM_example.config-test-1-2021-09-29-05h36m39s/sim.out
│     └── time: 18194100 | latency: 55.00 | file: simulation-2/416.gamess/instance-6-2D_DRAM_example.config-test-1-2021-09-29-09h44m21s/sim.out
│
├──── TIME
│     ├── list: [18226900, 18294700, 18214400, 18260500, 18257100, 18221900, 18181000, 18199200, 18238100, 18194100]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 18228790.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [56.0, 57.0, 57.0, 57.0, 57.0, 56.0, 55.0, 56.0, 56.0, 55.0]
      ├── mean: 56.2
      └── err : 0.9

BENCHMARK: gamess | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 18288100 | latency: 59.00 | file: simulation-1/416.gamess/instance-12-3D_DRAM_example.config-test-1-2021-05-30-18h34m34s/sim.out
│     ├── time: 18427400 | latency: 61.00 | file: simulation-1/416.gamess/instance-17-3D_DRAM_example.config-test-1-2021-05-31-18h55m12s/sim.out
│     ├── time: 18277800 | latency: 59.00 | file: simulation-1/416.gamess/instance-2-3D_DRAM_example.config-test-1-2021-05-30-19h05m25s/sim.out
│     ├── time: 18348300 | latency: 60.00 | file: simulation-1/416.gamess/instance-22-3D_DRAM_example.config-test-1-2021-05-31-06h15m17s/sim.out
│     ├── time: 18338400 | latency: 61.00 | file: simulation-1/416.gamess/instance-7-3D_DRAM_example.config-test-1-2021-05-31-19h47m34s/sim.out
│     ├── time: 18327100 | latency: 60.00 | file: simulation-2/416.gamess/instance-12-3D_DRAM_example.config-test-1-2021-09-29-01h41m10s/sim.out
│     ├── time: 18401100 | latency: 62.00 | file: simulation-2/416.gamess/instance-22-3D_DRAM_example.config-test-1-2021-09-28-23h48m33s/sim.out
│     ├── time: 18416600 | latency: 63.00 | file: simulation-2/416.gamess/instance-17-3D_DRAM_example.config-test-1-2021-09-29-12h47m19s/sim.out
│     ├── time: 18384100 | latency: 63.00 | file: simulation-2/416.gamess/instance-2-3D_DRAM_example.config-test-1-2021-09-29-10h24m32s/sim.out
│     └── time: 18417400 | latency: 63.00 | file: simulation-2/416.gamess/instance-7-3D_DRAM_example.config-test-1-2021-09-29-11h40m55s/sim.out
│
├──── TIME
│     ├── list: [18288100, 18427400, 18277800, 18348300, 18338400, 18327100, 18401100, 18416600, 18384100, 18417400]
│     ├── norm: [1.003357674645716, 1.0072534668510553, 1.0034807624736473, 1.004808192546754, 1.0044530620963898, 1.0057732728200681, 1.0121060447720147, 1.0119455800254957, 1.008005219841979, 1.0122732094470186]
│     ├── mean: 18362630.0
│     └── err : 0.0041987869531112665
│
└──── LATENCY
      ├── list: [59.0, 61.0, 59.0, 60.0, 61.0, 60.0, 62.0, 63.0, 63.0, 63.0]
      ├── mean: 61.1
      └── err : 1.8

BENCHMARK: gamess | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 24311900 | latency: 293.00 | file: simulation-1/416.gamess/instance-13-PCM_MLC_example.config-test-1-2021-06-08-09h29m45s/sim.out
│     ├── time: 24584600 | latency: 294.00 | file: simulation-1/416.gamess/instance-18-PCM_MLC_example.config-test-1-2021-06-07-21h02m59s/sim.out
│     ├── time: 24919700 | latency: 293.00 | file: simulation-1/416.gamess/instance-23-PCM_MLC_example.config-test-1-2021-06-08-14h25m04s/sim.out
│     ├── time: 24475700 | latency: 293.00 | file: simulation-1/416.gamess/instance-3-PCM_MLC_example.config-test-1-2021-06-08-09h48m42s/sim.out
│     ├── time: 24851300 | latency: 293.00 | file: simulation-1/416.gamess/instance-8-PCM_MLC_example.config-test-1-2021-06-08-13h15m56s/sim.out
│     ├── time: 24311900 | latency: 293.00 | file: simulation-2/416.gamess/instance-13-PCM_MLC_example.config-test-1-2021-09-30-04h18m31s/sim.out
│     ├── time: 19948000 | latency: 122.00 | file: simulation-2/416.gamess/instance-23-PCM_MLC_example.config-test-1-2021-09-30-12h06m48s/sim.out
│     ├── time: 19893100 | latency: 122.00 | file: simulation-2/416.gamess/instance-3-PCM_MLC_example.config-test-1-2021-09-30-15h41m50s/sim.out
│     ├── time: 20038300 | latency: 123.00 | file: simulation-2/416.gamess/instance-18-PCM_MLC_example.config-test-1-2021-09-30-00h37m26s/sim.out
│     └── time: 19969500 | latency: 123.00 | file: simulation-2/416.gamess/instance-8-PCM_MLC_example.config-test-1-2021-09-30-03h42m05s/sim.out
│
├──── TIME
│     ├── list: [24311900, 24584600, 24919700, 24475700, 24851300, 24311900, 19948000, 19893100, 20038300, 19969500]
│     ├── norm: [1.33384722580362, 1.343809955888864, 1.3681318078004217, 1.3403630787765943, 1.3611855113900893, 1.3342132269412081, 1.0971893735218086, 1.0930755198030682, 1.0987054572570607, 1.097581083977773]
│     ├── mean: 22730400.0
│     └── err : 0.15191758197406968
│
└──── LATENCY
      ├── list: [293.0, 294.0, 293.0, 293.0, 293.0, 293.0, 122.0, 122.0, 123.0, 123.0]
      ├── mean: 224.9
      └── err : 102.5

BENCHMARK: gamess | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 17661700 | latency: 35.00 | file: simulation-1/416.gamess/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-28-20h43m32s/sim.out
│     ├── time: 17688500 | latency: 35.00 | file: simulation-1/416.gamess/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-29-12h03m07s/sim.out
│     ├── time: 17669400 | latency: 35.00 | file: simulation-1/416.gamess/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-28-21h32m06s/sim.out
│     ├── time: 17661000 | latency: 35.00 | file: simulation-1/416.gamess/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-28-18h10m50s/sim.out
│     ├── time: 17639900 | latency: 35.00 | file: simulation-1/416.gamess/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-29-11h39m05s/sim.out
│     ├── time: 17607100 | latency: 33.00 | file: simulation-2/416.gamess/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-28-17h31m00s/sim.out
│     ├── time: 17659400 | latency: 34.00 | file: simulation-2/416.gamess/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-28-07h10m51s/sim.out
│     ├── time: 17663700 | latency: 34.00 | file: simulation-2/416.gamess/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-28-07h01m34s/sim.out
│     ├── time: 17685500 | latency: 34.00 | file: simulation-2/416.gamess/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-28-18h18m58s/sim.out
│     └── time: 17662200 | latency: 34.00 | file: simulation-2/416.gamess/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-28-07h16m44s/sim.out
│
├──── TIME
│     ├── list: [17661700, 17688500, 17669400, 17661000, 17639900, 17607100, 17659400, 17663700, 17685500, 17662200]
│     ├── norm: [0.9689908870954468, 0.966864720383499, 0.9700786191145467, 0.9671695736699433, 0.9661939738512688, 0.9662603789945066, 0.9713107089819042, 0.9705756296980087, 0.9697007912008379, 0.9707652480749254]
│     ├── mean: 17659840.0
│     └── err : 0.0023189171733883907
│
└──── LATENCY
      ├── list: [35.0, 35.0, 35.0, 35.0, 35.0, 33.0, 34.0, 34.0, 34.0, 34.0]
      ├── mean: 34.4
      └── err : 0.8

BENCHMARK: gamess | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 17887000 | latency: 42.00 | file: simulation-1/416.gamess/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-28-21h49m57s/sim.out
│     ├── time: 17905300 | latency: 43.00 | file: simulation-1/416.gamess/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-29-10h40m54s/sim.out
│     ├── time: 17869100 | latency: 43.00 | file: simulation-1/416.gamess/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-29-12h31m50s/sim.out
│     ├── time: 17867600 | latency: 43.00 | file: simulation-1/416.gamess/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-29-05h13m19s/sim.out
│     ├── time: 17872400 | latency: 42.00 | file: simulation-1/416.gamess/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-29-10h59m32s/sim.out
│     ├── time: 17778100 | latency: 38.00 | file: simulation-2/416.gamess/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-28-17h37m51s/sim.out
│     ├── time: 17730300 | latency: 37.00 | file: simulation-2/416.gamess/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-28-07h27m24s/sim.out
│     ├── time: 17722700 | latency: 37.00 | file: simulation-2/416.gamess/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-28-07h17m44s/sim.out
│     ├── time: 17717500 | latency: 37.00 | file: simulation-2/416.gamess/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-28-15h22m02s/sim.out
│     └── time: 17734300 | latency: 37.00 | file: simulation-2/416.gamess/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-28-22h11m51s/sim.out
│
├──── TIME
│     ├── list: [17887000, 17905300, 17869100, 17867600, 17872400, 17778100, 17730300, 17722700, 17717500, 17734300]
│     ├── norm: [0.9813517383647247, 0.9787151470097897, 0.9810424718903724, 0.9784836121683415, 0.9789287455291366, 0.9756446912780775, 0.975210384467301, 0.9738175304408985, 0.9714553599333264, 0.9747280711879126]
│     ├── mean: 17808430.0
│     └── err : 0.0038206515608198988
│
└──── LATENCY
      ├── list: [42.0, 43.0, 43.0, 43.0, 42.0, 38.0, 37.0, 37.0, 37.0, 37.0]
      ├── mean: 39.9
      └── err : 3.4

BENCHMARK: gobmk | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 15406400 | latency: 57.00 | file: simulation-1/445.gobmk/instance-1-2D_DRAM_example.config-test-1-2021-05-28-07h34m27s/sim.out
│     ├── time: 15400600 | latency: 58.00 | file: simulation-1/445.gobmk/instance-11-2D_DRAM_example.config-test-1-2021-05-28-00h09m21s/sim.out
│     ├── time: 15410100 | latency: 57.00 | file: simulation-1/445.gobmk/instance-16-2D_DRAM_example.config-test-1-2021-05-28-16h08m12s/sim.out
│     ├── time: 15389700 | latency: 57.00 | file: simulation-1/445.gobmk/instance-21-2D_DRAM_example.config-test-1-2021-05-28-03h06m01s/sim.out
│     ├── time: 15399300 | latency: 58.00 | file: simulation-1/445.gobmk/instance-6-2D_DRAM_example.config-test-1-2021-05-28-17h17m24s/sim.out
│     ├── time: 15406700 | latency: 57.00 | file: simulation-2/445.gobmk/instance-1-2D_DRAM_example.config-test-1-2021-09-11-12h32m05s/sim.out
│     ├── time: 15394000 | latency: 58.00 | file: simulation-2/445.gobmk/instance-11-2D_DRAM_example.config-test-1-2021-09-11-19h07m25s/sim.out
│     ├── time: 15410300 | latency: 58.00 | file: simulation-2/445.gobmk/instance-16-2D_DRAM_example.config-test-1-2021-09-11-23h36m26s/sim.out
│     ├── time: 15392500 | latency: 58.00 | file: simulation-2/445.gobmk/instance-21-2D_DRAM_example.config-test-1-2021-09-11-19h07m57s/sim.out
│     └── time: 15410800 | latency: 58.00 | file: simulation-2/445.gobmk/instance-6-2D_DRAM_example.config-test-1-2021-09-11-09h31m53s/sim.out
│
├──── TIME
│     ├── list: [15406400, 15400600, 15410100, 15389700, 15399300, 15406700, 15394000, 15410300, 15392500, 15410800]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 15402040.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [57.0, 58.0, 57.0, 57.0, 58.0, 57.0, 58.0, 58.0, 58.0, 58.0]
      ├── mean: 57.6
      └── err : 0.6

BENCHMARK: gobmk | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 15403300 | latency: 59.00 | file: simulation-1/445.gobmk/instance-22-3D_DRAM_example.config-test-1-2021-05-29-02h36m52s/sim.out
│     ├── time: 15398200 | latency: 58.00 | file: simulation-1/445.gobmk/instance-12-3D_DRAM_example.config-test-1-2021-05-28-10h03m42s/sim.out
│     ├── time: 15400400 | latency: 60.00 | file: simulation-1/445.gobmk/instance-17-3D_DRAM_example.config-test-1-2021-05-28-21h35m12s/sim.out
│     ├── time: 15410700 | latency: 59.00 | file: simulation-1/445.gobmk/instance-2-3D_DRAM_example.config-test-1-2021-05-28-16h33m00s/sim.out
│     ├── time: 15413400 | latency: 60.00 | file: simulation-1/445.gobmk/instance-7-3D_DRAM_example.config-test-1-2021-05-29-00h24m58s/sim.out
│     ├── time: 15401200 | latency: 59.00 | file: simulation-2/445.gobmk/instance-12-3D_DRAM_example.config-test-1-2021-09-12-14h06m06s/sim.out
│     ├── time: 15407700 | latency: 60.00 | file: simulation-2/445.gobmk/instance-17-3D_DRAM_example.config-test-1-2021-09-11-22h54m43s/sim.out
│     ├── time: 15398500 | latency: 59.00 | file: simulation-2/445.gobmk/instance-2-3D_DRAM_example.config-test-1-2021-09-12-01h21m50s/sim.out
│     ├── time: 15422300 | latency: 59.00 | file: simulation-2/445.gobmk/instance-22-3D_DRAM_example.config-test-1-2021-09-12-16h06m11s/sim.out
│     └── time: 15421500 | latency: 60.00 | file: simulation-2/445.gobmk/instance-7-3D_DRAM_example.config-test-1-2021-09-12-03h12m56s/sim.out
│
├──── TIME
│     ├── list: [15403300, 15398200, 15400400, 15410700, 15413400, 15401200, 15407700, 15398500, 15422300, 15421500]
│     ├── norm: [0.9997987849205525, 0.9998441619157695, 0.999370542696024, 1.00136454901655, 1.0009156260349497, 0.9996430124556199, 1.0008899571261531, 0.9992342783722575, 1.0019360077960044, 1.0006943182703039]
│     ├── mean: 15407720.0
│     └── err : 0.0010656488064955116
│
└──── LATENCY
      ├── list: [59.0, 58.0, 60.0, 59.0, 60.0, 59.0, 60.0, 59.0, 59.0, 60.0]
      ├── mean: 59.3
      └── err : 0.8

BENCHMARK: gobmk | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 36088400 | latency: 368.00 | file: simulation-1/445.gobmk/instance-13-PCM_MLC_example.config-test-1-2021-06-06-05h30m40s/sim.out
│     ├── time: 36221100 | latency: 369.00 | file: simulation-1/445.gobmk/instance-18-PCM_MLC_example.config-test-1-2021-06-05-12h06m42s/sim.out
│     ├── time: 36318900 | latency: 369.00 | file: simulation-1/445.gobmk/instance-23-PCM_MLC_example.config-test-1-2021-06-06-09h45m26s/sim.out
│     ├── time: 36302600 | latency: 368.00 | file: simulation-1/445.gobmk/instance-3-PCM_MLC_example.config-test-1-2021-06-06-05h55m01s/sim.out
│     ├── time: 36220700 | latency: 368.00 | file: simulation-1/445.gobmk/instance-8-PCM_MLC_example.config-test-1-2021-06-06-09h29m18s/sim.out
│     ├── time: 36212200 | latency: 369.00 | file: simulation-2/445.gobmk/instance-13-PCM_MLC_example.config-test-1-2021-09-20-13h14m16s/sim.out
│     ├── time: 36222400 | latency: 368.00 | file: simulation-2/445.gobmk/instance-18-PCM_MLC_example.config-test-1-2021-09-20-12h23m55s/sim.out
│     ├── time: 36383100 | latency: 369.00 | file: simulation-2/445.gobmk/instance-23-PCM_MLC_example.config-test-1-2021-09-20-13h48m08s/sim.out
│     ├── time: 36020300 | latency: 367.00 | file: simulation-2/445.gobmk/instance-3-PCM_MLC_example.config-test-1-2021-09-19-23h31m36s/sim.out
│     └── time: 36167600 | latency: 368.00 | file: simulation-2/445.gobmk/instance-8-PCM_MLC_example.config-test-1-2021-09-19-16h52m02s/sim.out
│
├──── TIME
│     ├── list: [36088400, 36221100, 36318900, 36302600, 36220700, 36212200, 36222400, 36383100, 36020300, 36167600]
│     ├── norm: [2.3424291203655625, 2.3519278469670013, 2.356824420347694, 2.3588893870575776, 2.3521004201489677, 2.3504189735634498, 2.3530206573989867, 2.3609598774845395, 2.3401201884034433, 2.346899576920082]
│     ├── mean: 36215730.0
│     └── err : 0.007901579832558792
│
└──── LATENCY
      ├── list: [368.0, 369.0, 369.0, 368.0, 368.0, 369.0, 368.0, 369.0, 367.0, 368.0]
      ├── mean: 368.3
      └── err : 0.8

BENCHMARK: gobmk | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 15315900 | latency: 36.00 | file: simulation-1/445.gobmk/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-07h27m59s/sim.out
│     ├── time: 15299000 | latency: 36.00 | file: simulation-1/445.gobmk/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-17h46m28s/sim.out
│     ├── time: 15312000 | latency: 37.00 | file: simulation-1/445.gobmk/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-08h49m43s/sim.out
│     ├── time: 15300200 | latency: 36.00 | file: simulation-1/445.gobmk/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-03h54m50s/sim.out
│     ├── time: 15299800 | latency: 36.00 | file: simulation-1/445.gobmk/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-14h53m59s/sim.out
│     ├── time: 15308000 | latency: 37.00 | file: simulation-2/445.gobmk/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-12h02m46s/sim.out
│     ├── time: 15302300 | latency: 36.00 | file: simulation-2/445.gobmk/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-20h09m10s/sim.out
│     ├── time: 15302400 | latency: 36.00 | file: simulation-2/445.gobmk/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-17h27m41s/sim.out
│     ├── time: 15306900 | latency: 36.67 | file: simulation-2/445.gobmk/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-13h52m59s/sim.out
│     └── time: 15311900 | latency: 36.00 | file: simulation-2/445.gobmk/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-11-04h46m06s/sim.out
│
├──── TIME
│     ├── list: [15315900, 15299000, 15312000, 15300200, 15299800, 15308000, 15302300, 15302400, 15306900, 15311900]
│     ├── norm: [0.9941258178419358, 0.9934028544342428, 0.9936340452041194, 0.994184422048513, 0.993538667342022, 0.9935936962490345, 0.9940431336884501, 0.992998189522592, 0.9944388500893292, 0.9935824227165364]
│     ├── mean: 15305840.0
│     └── err : 0.0005077992618961469
│
└──── LATENCY
      ├── list: [36.0, 36.0, 37.0, 36.0, 36.0, 37.0, 36.0, 36.0, 36.67, 36.0]
      ├── mean: 36.27
      └── err : 0.53

BENCHMARK: gobmk | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 15340200 | latency: 45.00 | file: simulation-1/445.gobmk/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-27-08h49m03s/sim.out
│     ├── time: 15350900 | latency: 46.00 | file: simulation-1/445.gobmk/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-27-14h48m16s/sim.out
│     ├── time: 15347600 | latency: 46.00 | file: simulation-1/445.gobmk/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-27-17h27m08s/sim.out
│     ├── time: 15347600 | latency: 46.00 | file: simulation-1/445.gobmk/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-27-08h45m07s/sim.out
│     ├── time: 15335700 | latency: 45.00 | file: simulation-1/445.gobmk/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-27-15h47m13s/sim.out
│     ├── time: 15343200 | latency: 46.00 | file: simulation-2/445.gobmk/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-10-09h43m23s/sim.out
│     ├── time: 15341100 | latency: 46.06 | file: simulation-2/445.gobmk/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-10-14h22m41s/sim.out
│     ├── time: 15357700 | latency: 46.00 | file: simulation-2/445.gobmk/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-10-21h19m56s/sim.out
│     ├── time: 15342400 | latency: 46.00 | file: simulation-2/445.gobmk/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-11-01h34m29s/sim.out
│     └── time: 15342300 | latency: 45.00 | file: simulation-2/445.gobmk/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-10-16h39m15s/sim.out
│
├──── TIME
│     ├── list: [15340200, 15350900, 15347600, 15347600, 15335700, 15343200, 15341100, 15357700, 15342400, 15342300]
│     ├── norm: [0.9957030844324437, 0.996772853005727, 0.9959442184022167, 0.9972644041144402, 0.9958699421402272, 0.9958784165330667, 0.9965635962063142, 0.9965866985068428, 0.9967451681013481, 0.9955550652788954]
│     ├── mean: 15344870.0
│     └── err : 0.000666029874637708
│
└──── LATENCY
      ├── list: [45.0, 46.0, 46.0, 46.0, 45.0, 46.0, 46.06, 46.0, 46.0, 45.0]
      ├── mean: 45.71
      └── err : 0.6

BENCHMARK: h264ref | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 75931309700 | latency: 62.33 | file: simulation-1/464.h264ref/instance-21-2D_DRAM_example.config-test-1-2021-05-23-10h40m32s/sim.out
│     ├── time: 75987825400 | latency: 62.42 | file: simulation-1/464.h264ref/instance-1-2D_DRAM_example.config-test-1-2021-05-23-11h59m40s/sim.out
│     ├── time: 76202890300 | latency: 63.78 | file: simulation-1/464.h264ref/instance-11-2D_DRAM_example.config-test-1-2021-05-23-07h18m11s/sim.out
│     ├── time: 76080895000 | latency: 62.82 | file: simulation-1/464.h264ref/instance-16-2D_DRAM_example.config-test-1-2021-05-23-20h46m09s/sim.out
│     ├── time: 76326844600 | latency: 64.26 | file: simulation-1/464.h264ref/instance-6-2D_DRAM_example.config-test-1-2021-05-23-21h04m52s/sim.out
│     ├── time: 76027379900 | latency: 62.82 | file: simulation-2/464.h264ref/instance-1-2D_DRAM_example.config-test-1-2021-09-06-22h06m36s/sim.out
│     ├── time: 76215092100 | latency: 63.85 | file: simulation-2/464.h264ref/instance-11-2D_DRAM_example.config-test-1-2021-09-07-03h43m49s/sim.out
│     ├── time: 76269916600 | latency: 63.85 | file: simulation-2/464.h264ref/instance-16-2D_DRAM_example.config-test-1-2021-09-07-02h51m34s/sim.out
│     ├── time: 76276563400 | latency: 64.17 | file: simulation-2/464.h264ref/instance-21-2D_DRAM_example.config-test-1-2021-09-07-03h56m47s/sim.out
│     └── time: 76166801000 | latency: 64.20 | file: simulation-2/464.h264ref/instance-6-2D_DRAM_example.config-test-1-2021-09-06-16h28m46s/sim.out
│
├──── TIME
│     ├── list: [75931309700, 75987825400, 76202890300, 76080895000, 76326844600, 76027379900, 76215092100, 76269916600, 76276563400, 76166801000]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 76148551800.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [62.33, 62.42, 63.78, 62.82, 64.26, 62.82, 63.85, 63.85, 64.17, 64.2]
      ├── mean: 63.45
      └── err : 0.9

BENCHMARK: h264ref | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 76926480700 | latency: 68.04 | file: simulation-1/464.h264ref/instance-12-3D_DRAM_example.config-test-1-2021-05-23-17h35m04s/sim.out
│     ├── time: 77241099000 | latency: 70.28 | file: simulation-1/464.h264ref/instance-17-3D_DRAM_example.config-test-1-2021-05-24-01h19m47s/sim.out
│     ├── time: 77006521100 | latency: 68.16 | file: simulation-1/464.h264ref/instance-2-3D_DRAM_example.config-test-1-2021-05-24-00h21m56s/sim.out
│     ├── time: 77072938300 | latency: 69.12 | file: simulation-1/464.h264ref/instance-22-3D_DRAM_example.config-test-1-2021-05-24-03h19m41s/sim.out
│     ├── time: 77422353900 | latency: 70.66 | file: simulation-1/464.h264ref/instance-7-3D_DRAM_example.config-test-1-2021-05-24-02h27m05s/sim.out
│     ├── time: 77155706600 | latency: 69.34 | file: simulation-2/464.h264ref/instance-12-3D_DRAM_example.config-test-1-2021-09-07-12h31m24s/sim.out
│     ├── time: 77274153400 | latency: 70.16 | file: simulation-2/464.h264ref/instance-17-3D_DRAM_example.config-test-1-2021-09-07-10h49m35s/sim.out
│     ├── time: 77002697000 | latency: 68.23 | file: simulation-2/464.h264ref/instance-2-3D_DRAM_example.config-test-1-2021-09-07-12h01m25s/sim.out
│     ├── time: 77124877400 | latency: 69.30 | file: simulation-2/464.h264ref/instance-22-3D_DRAM_example.config-test-1-2021-09-07-13h22m57s/sim.out
│     └── time: 77203797900 | latency: 70.17 | file: simulation-2/464.h264ref/instance-7-3D_DRAM_example.config-test-1-2021-09-07-08h09m46s/sim.out
│
├──── TIME
│     ├── list: [76926480700, 77241099000, 77006521100, 77072938300, 77422353900, 77155706600, 77274153400, 77002697000, 77124877400, 77203797900]
│     ├── norm: [1.013106200906212, 1.0164930841671382, 1.0105459359459492, 1.013039322158342, 1.0143528702875266, 1.0148410572807336, 1.0138956900899685, 1.0096077252036748, 1.0111215550647108, 1.0136148149375475]
│     ├── mean: 77143062530.0
│     └── err : 0.0024432523365300884
│
└──── LATENCY
      ├── list: [68.04, 70.28, 68.16, 69.12, 70.66, 69.34, 70.16, 68.23, 69.3, 70.17]
      ├── mean: 69.35
      └── err : 1.13

BENCHMARK: h264ref | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 130341866600 | latency: 385.05 | file: simulation-1/464.h264ref/instance-13-PCM_MLC_example.config-test-1-2021-05-28-17h04m50s/sim.out
│     ├── time: 130493849600 | latency: 386.53 | file: simulation-1/464.h264ref/instance-18-PCM_MLC_example.config-test-1-2021-05-28-18h14m35s/sim.out
│     ├── time: 130804522800 | latency: 385.80 | file: simulation-1/464.h264ref/instance-23-PCM_MLC_example.config-test-1-2021-05-28-17h37m19s/sim.out
│     ├── time: 129864206900 | latency: 384.14 | file: simulation-1/464.h264ref/instance-3-PCM_MLC_example.config-test-1-2021-05-28-16h34m41s/sim.out
│     ├── time: 130282033700 | latency: 384.32 | file: simulation-1/464.h264ref/instance-8-PCM_MLC_example.config-test-1-2021-05-28-21h57m18s/sim.out
│     ├── time: 130368733500 | latency: 385.22 | file: simulation-2/464.h264ref/instance-13-PCM_MLC_example.config-test-1-2021-09-12-03h01m11s/sim.out
│     ├── time: 130218042100 | latency: 383.95 | file: simulation-2/464.h264ref/instance-18-PCM_MLC_example.config-test-1-2021-09-11-23h41m20s/sim.out
│     ├── time: 130446895700 | latency: 386.28 | file: simulation-2/464.h264ref/instance-23-PCM_MLC_example.config-test-1-2021-09-11-22h23m15s/sim.out
│     ├── time: 130214648900 | latency: 382.75 | file: simulation-2/464.h264ref/instance-3-PCM_MLC_example.config-test-1-2021-09-12-08h23m32s/sim.out
│     └── time: 129672402800 | latency: 383.98 | file: simulation-2/464.h264ref/instance-8-PCM_MLC_example.config-test-1-2021-09-11-22h31m31s/sim.out
│
├──── TIME
│     ├── list: [130341866600, 130493849600, 130804522800, 129864206900, 130282033700, 130368733500, 130218042100, 130446895700, 130214648900, 129672402800]
│     ├── norm: [1.7165760358272866, 1.7172994346539097, 1.7165296786649573, 1.706922702473466, 1.7068966283456188, 1.7147603096604938, 1.7085597945501925, 1.7103322189813435, 1.7071383803324311, 1.7024793098504951]
│     ├── mean: 130270720260.0
│     └── err : 0.006129547851936978
│
└──── LATENCY
      ├── list: [385.05, 386.53, 385.8, 384.14, 384.32, 385.22, 383.95, 386.28, 382.75, 383.98]
      ├── mean: 384.8
      └── err : 1.39

BENCHMARK: h264ref | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 71888517000 | latency: 38.07 | file: simulation-1/464.h264ref/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-22-20h29m47s/sim.out
│     ├── time: 71850257400 | latency: 37.84 | file: simulation-1/464.h264ref/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-23-07h43m30s/sim.out
│     ├── time: 72013075800 | latency: 38.66 | file: simulation-1/464.h264ref/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-22-19h57m02s/sim.out
│     ├── time: 71804722800 | latency: 37.93 | file: simulation-1/464.h264ref/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-22-17h43m16s/sim.out
│     ├── time: 71878707100 | latency: 37.90 | file: simulation-1/464.h264ref/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-23-04h43m59s/sim.out
│     ├── time: 71887658600 | latency: 38.37 | file: simulation-2/464.h264ref/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-07h05m08s/sim.out
│     ├── time: 71894637000 | latency: 38.26 | file: simulation-2/464.h264ref/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-06h45m44s/sim.out
│     ├── time: 71778474800 | latency: 37.50 | file: simulation-2/464.h264ref/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-06h07m25s/sim.out
│     ├── time: 71907560200 | latency: 38.36 | file: simulation-2/464.h264ref/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-02h22m08s/sim.out
│     └── time: 71843527900 | latency: 38.17 | file: simulation-2/464.h264ref/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-15h44m20s/sim.out
│
├──── TIME
│     ├── list: [71888517000, 71850257400, 72013075800, 71804722800, 71878707100, 71887658600, 71894637000, 71778474800, 71907560200, 71843527900]
│     ├── norm: [0.9467572373508, 0.9455495932641862, 0.9450176432481066, 0.9437944019980312, 0.9417225024392007, 0.9455495992963977, 0.9433123416772726, 0.941111227070622, 0.9427215516109632, 0.9432394029519502]
│     ├── mean: 71874713860.0
│     └── err : 0.0021292541567248247
│
└──── LATENCY
      ├── list: [38.07, 37.84, 38.66, 37.93, 37.9, 38.37, 38.26, 37.5, 38.36, 38.17]
      ├── mean: 38.11
      └── err : 0.39

BENCHMARK: h264ref | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 73563718800 | latency: 47.75 | file: simulation-1/464.h264ref/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-22-18h49m23s/sim.out
│     ├── time: 73577348000 | latency: 48.27 | file: simulation-1/464.h264ref/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-23-04h53m06s/sim.out
│     ├── time: 73688553100 | latency: 48.97 | file: simulation-1/464.h264ref/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-23-06h13m46s/sim.out
│     ├── time: 73737755400 | latency: 48.97 | file: simulation-1/464.h264ref/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-22-21h11m19s/sim.out
│     ├── time: 73595211700 | latency: 48.22 | file: simulation-1/464.h264ref/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-23-03h54m58s/sim.out
│     ├── time: 73665030300 | latency: 48.72 | file: simulation-2/464.h264ref/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-06-01h21m04s/sim.out
│     ├── time: 73647072400 | latency: 48.92 | file: simulation-2/464.h264ref/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-06-01h33m14s/sim.out
│     ├── time: 73631392400 | latency: 48.46 | file: simulation-2/464.h264ref/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-06-09h52m15s/sim.out
│     ├── time: 73691099800 | latency: 48.83 | file: simulation-2/464.h264ref/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-06-14h32m01s/sim.out
│     └── time: 73546695600 | latency: 47.82 | file: simulation-2/464.h264ref/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-06-08h27m44s/sim.out
│
├──── TIME
│     ├── list: [73563718800, 73577348000, 73688553100, 73737755400, 73595211700, 73665030300, 73647072400, 73631392400, 73691099800, 73546695600]
│     ├── norm: [0.9688193064316393, 0.9682781105090027, 0.9670047003453358, 0.969201997426555, 0.9642113739364512, 0.9689276468147761, 0.966305627543813, 0.9654054400788475, 0.9661040890575833, 0.9656004274093118]
│     ├── mean: 73634387750.0
│     └── err : 0.002046975815316543
│
└──── LATENCY
      ├── list: [47.75, 48.27, 48.97, 48.97, 48.22, 48.72, 48.92, 48.46, 48.83, 47.82]
      ├── mean: 48.49
      └── err : 0.54

BENCHMARK: hmmer | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 11649137300 | latency: 57.65 | file: simulation-1/456.hmmer/instance-21-2D_DRAM_example.config-test-1-2021-05-27-11h04m45s/sim.out
│     ├── time: 11698484800 | latency: 57.58 | file: simulation-1/456.hmmer/instance-1-2D_DRAM_example.config-test-1-2021-05-27-13h03m58s/sim.out
│     ├── time: 11730073500 | latency: 58.67 | file: simulation-1/456.hmmer/instance-11-2D_DRAM_example.config-test-1-2021-05-27-07h22m24s/sim.out
│     ├── time: 11723822100 | latency: 57.82 | file: simulation-1/456.hmmer/instance-16-2D_DRAM_example.config-test-1-2021-05-27-19h53m26s/sim.out
│     ├── time: 11706617000 | latency: 59.06 | file: simulation-1/456.hmmer/instance-6-2D_DRAM_example.config-test-1-2021-05-27-20h07m31s/sim.out
│     ├── time: 11711987200 | latency: 57.99 | file: simulation-2/456.hmmer/instance-1-2D_DRAM_example.config-test-1-2021-09-10-21h46m00s/sim.out
│     ├── time: 11690694100 | latency: 58.84 | file: simulation-2/456.hmmer/instance-11-2D_DRAM_example.config-test-1-2021-09-11-05h20m40s/sim.out
│     ├── time: 11727046100 | latency: 58.58 | file: simulation-2/456.hmmer/instance-16-2D_DRAM_example.config-test-1-2021-09-11-02h47m50s/sim.out
│     ├── time: 11716671700 | latency: 59.00 | file: simulation-2/456.hmmer/instance-21-2D_DRAM_example.config-test-1-2021-09-11-02h26m55s/sim.out
│     └── time: 11723462100 | latency: 59.09 | file: simulation-2/456.hmmer/instance-6-2D_DRAM_example.config-test-1-2021-09-10-15h12m39s/sim.out
│
├──── TIME
│     ├── list: [11649137300, 11698484800, 11730073500, 11723822100, 11706617000, 11711987200, 11690694100, 11727046100, 11716671700, 11723462100]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 11707799590.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [57.65, 57.58, 58.67, 57.82, 59.06, 57.99, 58.84, 58.58, 59.0, 59.09]
      ├── mean: 58.43
      └── err : 0.71

BENCHMARK: hmmer | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 11790182200 | latency: 59.29 | file: simulation-1/456.hmmer/instance-12-3D_DRAM_example.config-test-1-2021-05-27-18h01m11s/sim.out
│     ├── time: 11769646000 | latency: 61.30 | file: simulation-1/456.hmmer/instance-17-3D_DRAM_example.config-test-1-2021-05-28-00h23m50s/sim.out
│     ├── time: 11720485300 | latency: 59.76 | file: simulation-1/456.hmmer/instance-2-3D_DRAM_example.config-test-1-2021-05-28-00h31m31s/sim.out
│     ├── time: 11729122400 | latency: 60.31 | file: simulation-1/456.hmmer/instance-22-3D_DRAM_example.config-test-1-2021-05-28-06h36m16s/sim.out
│     ├── time: 11624697300 | latency: 61.35 | file: simulation-1/456.hmmer/instance-7-3D_DRAM_example.config-test-1-2021-05-28-04h27m13s/sim.out
│     ├── time: 11744141600 | latency: 59.79 | file: simulation-2/456.hmmer/instance-2-3D_DRAM_example.config-test-1-2021-09-11-10h45m57s/sim.out
│     ├── time: 11743099300 | latency: 60.32 | file: simulation-2/456.hmmer/instance-12-3D_DRAM_example.config-test-1-2021-09-11-17h33m05s/sim.out
│     ├── time: 11751466700 | latency: 61.00 | file: simulation-2/456.hmmer/instance-17-3D_DRAM_example.config-test-1-2021-09-11-08h57m04s/sim.out
│     ├── time: 11753113900 | latency: 60.16 | file: simulation-2/456.hmmer/instance-22-3D_DRAM_example.config-test-1-2021-09-11-20h02m40s/sim.out
│     └── time: 11742475200 | latency: 61.20 | file: simulation-2/456.hmmer/instance-7-3D_DRAM_example.config-test-1-2021-09-11-07h25m17s/sim.out
│
├──── TIME
│     ├── list: [11790182200, 11769646000, 11720485300, 11729122400, 11624697300, 11744141600, 11743099300, 11751466700, 11753113900, 11742475200]
│     ├── norm: [1.0121077549665416, 1.0060829416130883, 0.9991825967671899, 1.000452096590582, 0.9930022738422211, 1.0027454264977338, 1.004482642309493, 1.0020824169864908, 1.0031102860038317, 1.001621799075889]
│     ├── mean: 11736842990.0
│     └── err : 0.005772157808449752
│
└──── LATENCY
      ├── list: [59.29, 61.3, 59.76, 60.31, 61.35, 59.79, 60.32, 61.0, 60.16, 61.2]
      ├── mean: 60.45
      └── err : 0.85

BENCHMARK: hmmer | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 14619734800 | latency: 365.61 | file: simulation-1/456.hmmer/instance-13-PCM_MLC_example.config-test-1-2021-06-05-01h35m37s/sim.out
│     ├── time: 14606495200 | latency: 366.81 | file: simulation-1/456.hmmer/instance-18-PCM_MLC_example.config-test-1-2021-06-04-06h15m30s/sim.out
│     ├── time: 14570822800 | latency: 366.07 | file: simulation-1/456.hmmer/instance-23-PCM_MLC_example.config-test-1-2021-06-05-03h20m45s/sim.out
│     ├── time: 14708200800 | latency: 365.20 | file: simulation-1/456.hmmer/instance-3-PCM_MLC_example.config-test-1-2021-06-04-23h38m42s/sim.out
│     ├── time: 14709914200 | latency: 365.06 | file: simulation-1/456.hmmer/instance-8-PCM_MLC_example.config-test-1-2021-06-05-03h42m48s/sim.out
│     ├── time: 14591096900 | latency: 366.01 | file: simulation-2/456.hmmer/instance-13-PCM_MLC_example.config-test-1-2021-09-19-08h09m23s/sim.out
│     ├── time: 14931043800 | latency: 364.89 | file: simulation-2/456.hmmer/instance-18-PCM_MLC_example.config-test-1-2021-09-19-07h29m42s/sim.out
│     ├── time: 14798556900 | latency: 366.64 | file: simulation-2/456.hmmer/instance-23-PCM_MLC_example.config-test-1-2021-09-19-06h48m47s/sim.out
│     ├── time: 14656142500 | latency: 364.10 | file: simulation-2/456.hmmer/instance-3-PCM_MLC_example.config-test-1-2021-09-18-17h04m06s/sim.out
│     └── time: 14488489900 | latency: 365.44 | file: simulation-2/456.hmmer/instance-8-PCM_MLC_example.config-test-1-2021-09-18-09h29m08s/sim.out
│
├──── TIME
│     ├── list: [14619734800, 14606495200, 14570822800, 14708200800, 14709914200, 14591096900, 14931043800, 14798556900, 14656142500, 14488489900]
│     ├── norm: [1.2550057934333043, 1.2485800896198114, 1.2421765984671793, 1.2545568053271638, 1.2565469768080735, 1.2458258919545266, 1.2771734229193457, 1.2619168351354908, 1.2508793346151366, 1.2358542021473333]
│     ├── mean: 14668049780.0
│     └── err : 0.013328790011932767
│
└──── LATENCY
      ├── list: [365.61, 366.81, 366.07, 365.2, 365.06, 366.01, 364.89, 366.64, 364.1, 365.44]
      ├── mean: 365.58
      └── err : 0.97

BENCHMARK: hmmer | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 11489700200 | latency: 36.23 | file: simulation-1/456.hmmer/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-16h29m57s/sim.out
│     ├── time: 11477438000 | latency: 36.00 | file: simulation-1/456.hmmer/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-03h26m57s/sim.out
│     ├── time: 11502940900 | latency: 37.00 | file: simulation-1/456.hmmer/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-18h03m43s/sim.out
│     ├── time: 11491134800 | latency: 36.09 | file: simulation-1/456.hmmer/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-12h40m35s/sim.out
│     ├── time: 11482381100 | latency: 36.00 | file: simulation-1/456.hmmer/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-21h59m04s/sim.out
│     ├── time: 11498868200 | latency: 37.00 | file: simulation-2/456.hmmer/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-20h38m38s/sim.out
│     ├── time: 11488424200 | latency: 36.75 | file: simulation-2/456.hmmer/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-04h34m39s/sim.out
│     ├── time: 11502454800 | latency: 36.00 | file: simulation-2/456.hmmer/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-02h19m44s/sim.out
│     ├── time: 11474572500 | latency: 37.00 | file: simulation-2/456.hmmer/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-22h17m36s/sim.out
│     └── time: 11494578000 | latency: 36.49 | file: simulation-2/456.hmmer/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-12h55m12s/sim.out
│
├──── TIME
│     ├── list: [11489700200, 11477438000, 11502940900, 11491134800, 11482381100, 11498868200, 11488424200, 11502454800, 11474572500, 11494578000]
│     ├── norm: [0.9863133985037673, 0.9811046640843607, 0.9806367283205856, 0.9801526073992542, 0.9808453714681192, 0.9818033441839827, 0.9826982129316, 0.9808484337756632, 0.9793372037555682, 0.9804764072210376]
│     ├── mean: 11490249270.0
│     └── err : 0.002232823925836236
│
└──── LATENCY
      ├── list: [36.23, 36.0, 37.0, 36.09, 36.0, 37.0, 36.75, 36.0, 37.0, 36.49]
      ├── mean: 36.46
      └── err : 0.52

BENCHMARK: hmmer | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 11579528400 | latency: 45.00 | file: simulation-1/456.hmmer/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-26-17h17m55s/sim.out
│     ├── time: 11602759100 | latency: 46.00 | file: simulation-1/456.hmmer/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-26-22h06m36s/sim.out
│     ├── time: 11565555600 | latency: 46.82 | file: simulation-1/456.hmmer/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-27-01h43m02s/sim.out
│     ├── time: 11582430400 | latency: 46.08 | file: simulation-1/456.hmmer/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-26-18h13m43s/sim.out
│     ├── time: 11591902000 | latency: 45.70 | file: simulation-1/456.hmmer/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-27-00h10m45s/sim.out
│     ├── time: 11580154600 | latency: 47.00 | file: simulation-2/456.hmmer/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-09-23h33m42s/sim.out
│     ├── time: 11569098600 | latency: 46.00 | file: simulation-2/456.hmmer/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-10-05h00m11s/sim.out
│     ├── time: 11591388000 | latency: 46.00 | file: simulation-2/456.hmmer/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-09-18h40m10s/sim.out
│     ├── time: 11575594600 | latency: 46.00 | file: simulation-2/456.hmmer/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-10-09h00m51s/sim.out
│     └── time: 11588382700 | latency: 45.44 | file: simulation-2/456.hmmer/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-10-01h26m16s/sim.out
│
├──── TIME
│     ├── list: [11579528400, 11602759100, 11565555600, 11582430400, 11591902000, 11580154600, 11569098600, 11591388000, 11575594600, 11588382700]
│     ├── norm: [0.9940245446330176, 0.991817256539069, 0.9859746914629307, 0.9879397948216905, 0.9902008411140468, 0.9887437889276381, 0.989598949475549, 0.9884320314900101, 0.9879592854001363, 0.9884778575775837]
│     ├── mean: 11582679400.0
│     └── err : 0.0026405849134497617
│
└──── LATENCY
      ├── list: [45.0, 46.0, 46.82, 46.08, 45.7, 47.0, 46.0, 46.0, 46.0, 45.44]
      ├── mean: 46.0
      └── err : 0.69

BENCHMARK: libquantum | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 245253400 | latency: 59.00 | file: simulation-1/462.libquantum/instance-1-2D_DRAM_example.config-test-1-2021-05-26-21h44m32s/sim.out
│     ├── time: 265871900 | latency: 60.00 | file: simulation-1/462.libquantum/instance-11-2D_DRAM_example.config-test-1-2021-05-26-18h00m13s/sim.out
│     ├── time: 235896300 | latency: 59.00 | file: simulation-1/462.libquantum/instance-16-2D_DRAM_example.config-test-1-2021-05-27-06h46m49s/sim.out
│     ├── time: 235353600 | latency: 59.00 | file: simulation-1/462.libquantum/instance-21-2D_DRAM_example.config-test-1-2021-05-26-21h02m50s/sim.out
│     ├── time: 263901400 | latency: 61.00 | file: simulation-1/462.libquantum/instance-6-2D_DRAM_example.config-test-1-2021-05-27-04h37m05s/sim.out
│     ├── time: 253483300 | latency: 60.00 | file: simulation-2/462.libquantum/instance-21-2D_DRAM_example.config-test-1-2021-09-10-12h47m37s/sim.out
│     ├── time: 235736500 | latency: 59.00 | file: simulation-2/462.libquantum/instance-1-2D_DRAM_example.config-test-1-2021-09-10-08h11m56s/sim.out
│     ├── time: 269955000 | latency: 60.00 | file: simulation-2/462.libquantum/instance-11-2D_DRAM_example.config-test-1-2021-09-10-14h58m58s/sim.out
│     ├── time: 263418900 | latency: 60.00 | file: simulation-2/462.libquantum/instance-16-2D_DRAM_example.config-test-1-2021-09-10-13h36m46s/sim.out
│     └── time: 263662000 | latency: 61.00 | file: simulation-2/462.libquantum/instance-6-2D_DRAM_example.config-test-1-2021-09-10-01h32m57s/sim.out
│
├──── TIME
│     ├── list: [245253400, 265871900, 235896300, 235353600, 263901400, 253483300, 235736500, 269955000, 263418900, 263662000]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 253253230.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [59.0, 60.0, 59.0, 59.0, 61.0, 60.0, 59.0, 60.0, 60.0, 61.0]
      ├── mean: 59.8
      └── err : 0.9

BENCHMARK: libquantum | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 267855100 | latency: 62.00 | file: simulation-1/462.libquantum/instance-12-3D_DRAM_example.config-test-1-2021-05-27-02h54m12s/sim.out
│     ├── time: 265639700 | latency: 64.00 | file: simulation-1/462.libquantum/instance-17-3D_DRAM_example.config-test-1-2021-05-27-10h28m48s/sim.out
│     ├── time: 245841500 | latency: 62.00 | file: simulation-1/462.libquantum/instance-2-3D_DRAM_example.config-test-1-2021-05-27-10h58m35s/sim.out
│     ├── time: 236266500 | latency: 63.00 | file: simulation-1/462.libquantum/instance-22-3D_DRAM_example.config-test-1-2021-05-27-15h05m29s/sim.out
│     ├── time: 264123900 | latency: 64.00 | file: simulation-1/462.libquantum/instance-7-3D_DRAM_example.config-test-1-2021-05-27-13h32m15s/sim.out
│     ├── time: 263803700 | latency: 63.00 | file: simulation-2/462.libquantum/instance-12-3D_DRAM_example.config-test-1-2021-09-11-00h00m24s/sim.out
│     ├── time: 245409900 | latency: 63.00 | file: simulation-2/462.libquantum/instance-17-3D_DRAM_example.config-test-1-2021-09-10-19h49m06s/sim.out
│     ├── time: 265709700 | latency: 62.00 | file: simulation-2/462.libquantum/instance-2-3D_DRAM_example.config-test-1-2021-09-10-21h46m51s/sim.out
│     ├── time: 267921500 | latency: 62.00 | file: simulation-2/462.libquantum/instance-22-3D_DRAM_example.config-test-1-2021-09-11-01h59m49s/sim.out
│     └── time: 263668900 | latency: 64.00 | file: simulation-2/462.libquantum/instance-7-3D_DRAM_example.config-test-1-2021-09-10-16h04m52s/sim.out
│
├──── TIME
│     ├── list: [267855100, 265639700, 245841500, 236266500, 264123900, 263803700, 245409900, 265709700, 267921500, 263668900]
│     ├── norm: [1.0921565205619983, 0.9991266470807935, 1.0421592030057276, 1.0038788444281286, 1.0008431179220725, 1.0407143192470667, 1.0410347994476885, 0.984274045674279, 1.0170929268932487, 1.000026169868999]
│     ├── mean: 258624040.0
│     └── err : 0.03735550961182832
│
└──── LATENCY
      ├── list: [62.0, 64.0, 62.0, 63.0, 64.0, 63.0, 63.0, 62.0, 62.0, 64.0]
      ├── mean: 62.9
      └── err : 1.0

BENCHMARK: libquantum | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 248168700 | latency: 358.00 | file: simulation-1/462.libquantum/instance-13-PCM_MLC_example.config-test-1-2021-06-04-03h58m14s/sim.out
│     ├── time: 256835000 | latency: 360.00 | file: simulation-1/462.libquantum/instance-18-PCM_MLC_example.config-test-1-2021-06-03-03h48m49s/sim.out
│     ├── time: 249190200 | latency: 359.00 | file: simulation-1/462.libquantum/instance-23-PCM_MLC_example.config-test-1-2021-06-04-04h37m30s/sim.out
│     ├── time: 239290200 | latency: 358.00 | file: simulation-1/462.libquantum/instance-3-PCM_MLC_example.config-test-1-2021-06-03-23h31m21s/sim.out
│     ├── time: 256503800 | latency: 358.00 | file: simulation-1/462.libquantum/instance-8-PCM_MLC_example.config-test-1-2021-06-04-04h51m07s/sim.out
│     ├── time: 265357200 | latency: 358.00 | file: simulation-2/462.libquantum/instance-13-PCM_MLC_example.config-test-1-2021-09-18-10h54m09s/sim.out
│     ├── time: 368068400 | latency: 358.00 | file: simulation-2/462.libquantum/instance-18-PCM_MLC_example.config-test-1-2021-09-18-09h54m06s/sim.out
│     ├── time: 238675300 | latency: 359.00 | file: simulation-2/462.libquantum/instance-23-PCM_MLC_example.config-test-1-2021-09-18-09h19m48s/sim.out
│     ├── time: 268785100 | latency: 356.00 | file: simulation-2/462.libquantum/instance-3-PCM_MLC_example.config-test-1-2021-09-17-16h38m36s/sim.out
│     └── time: 267315200 | latency: 358.00 | file: simulation-2/462.libquantum/instance-8-PCM_MLC_example.config-test-1-2021-09-17-09h14m54s/sim.out
│
├──── TIME
│     ├── list: [248168700, 256835000, 249190200, 239290200, 256503800, 265357200, 368068400, 238675300, 268785100, 267315200]
│     ├── norm: [1.0118868892337476, 0.9660103230164602, 1.056354847447798, 1.016726321585903, 0.9719683184704591, 1.046842928114002, 1.5613551571351911, 0.8841299475838565, 1.0203713552824039, 1.0138556181778187]
│     ├── mean: 265818910.0
│     └── err : 0.20367082527933966
│
└──── LATENCY
      ├── list: [358.0, 360.0, 359.0, 358.0, 358.0, 358.0, 358.0, 359.0, 356.0, 358.0]
      ├── mean: 358.2
      └── err : 1.2

BENCHMARK: libquantum | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 235068300 | latency: 36.00 | file: simulation-1/462.libquantum/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-13h46m35s/sim.out
│     ├── time: 297128500 | latency: 37.00 | file: simulation-1/462.libquantum/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-03h18m56s/sim.out
│     ├── time: 276249800 | latency: 37.00 | file: simulation-1/462.libquantum/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-05h08m06s/sim.out
│     ├── time: 263324600 | latency: 37.00 | file: simulation-1/462.libquantum/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-00h00m09s/sim.out
│     ├── time: 263337000 | latency: 37.00 | file: simulation-1/462.libquantum/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-08h49m20s/sim.out
│     ├── time: 265737000 | latency: 37.00 | file: simulation-2/462.libquantum/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-07h31m16s/sim.out
│     ├── time: 276224300 | latency: 37.00 | file: simulation-2/462.libquantum/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-15h32m08s/sim.out
│     ├── time: 269822800 | latency: 36.00 | file: simulation-2/462.libquantum/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-13h12m09s/sim.out
│     ├── time: 253231000 | latency: 37.00 | file: simulation-2/462.libquantum/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-09h23m01s/sim.out
│     └── time: 235796900 | latency: 37.00 | file: simulation-2/462.libquantum/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-23h57m04s/sim.out
│
├──── TIME
│     ├── list: [235068300, 297128500, 276249800, 263324600, 263337000, 265737000, 276224300, 269822800, 253231000, 235796900]
│     ├── norm: [0.9584711159967609, 1.1175626307255486, 1.1710645737131105, 1.1188467055528362, 0.9978613224484599, 1.0483412516722008, 1.171750238083623, 0.999510288751829, 0.9613243392938016, 0.8943150700518088]
│     ├── mean: 263592020.0
│     └── err : 0.11331023054481593
│
└──── LATENCY
      ├── list: [36.0, 37.0, 37.0, 37.0, 37.0, 37.0, 37.0, 36.0, 37.0, 37.0]
      ├── mean: 36.8
      └── err : 0.5

BENCHMARK: libquantum | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 245226400 | latency: 45.00 | file: simulation-1/462.libquantum/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-26-04h47m32s/sim.out
│     ├── time: 253512900 | latency: 46.00 | file: simulation-1/462.libquantum/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-26-09h59m48s/sim.out
│     ├── time: 265809300 | latency: 47.00 | file: simulation-1/462.libquantum/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-26-12h02m57s/sim.out
│     ├── time: 253382800 | latency: 47.00 | file: simulation-1/462.libquantum/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-26-05h09m23s/sim.out
│     ├── time: 267614100 | latency: 46.00 | file: simulation-1/462.libquantum/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-26-10h39m41s/sim.out
│     ├── time: 263288500 | latency: 47.00 | file: simulation-2/462.libquantum/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-09-10h18m17s/sim.out
│     ├── time: 235401100 | latency: 46.00 | file: simulation-2/462.libquantum/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-09-15h51m57s/sim.out
│     ├── time: 273834300 | latency: 46.00 | file: simulation-2/462.libquantum/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-09-06h29m12s/sim.out
│     ├── time: 263449400 | latency: 46.00 | file: simulation-2/462.libquantum/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-09-20h16m37s/sim.out
│     └── time: 267637200 | latency: 46.00 | file: simulation-2/462.libquantum/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-09-12h50m11s/sim.out
│
├──── TIME
│     ├── list: [245226400, 253512900, 265809300, 253382800, 267614100, 263288500, 235401100, 273834300, 263449400, 267637200]
│     ├── norm: [0.999889909783106, 0.9535152078877084, 1.126805719292757, 1.076604734323163, 1.0140685119518122, 1.038681838211827, 0.9985772249948566, 1.0143701728065788, 1.0001157851619606, 1.0150768787311026]
│     ├── mean: 258915600.0
│     └── err : 0.056096402268787426
│
└──── LATENCY
      ├── list: [45.0, 46.0, 47.0, 47.0, 46.0, 47.0, 46.0, 46.0, 46.0, 46.0]
      ├── mean: 46.2
      └── err : 0.8

BENCHMARK: mcf | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 25761885800 | latency: 56.69 | file: simulation-1/429.mcf/instance-21-2D_DRAM_example.config-test-1-2021-05-28-03h14m00s/sim.out
│     ├── time: 25888948800 | latency: 57.08 | file: simulation-1/429.mcf/instance-1-2D_DRAM_example.config-test-1-2021-05-28-07h46m02s/sim.out
│     ├── time: 26148418400 | latency: 57.75 | file: simulation-1/429.mcf/instance-11-2D_DRAM_example.config-test-1-2021-05-28-00h17m00s/sim.out
│     ├── time: 25988647600 | latency: 57.31 | file: simulation-1/429.mcf/instance-16-2D_DRAM_example.config-test-1-2021-05-28-16h19m36s/sim.out
│     ├── time: 26243840600 | latency: 57.98 | file: simulation-1/429.mcf/instance-6-2D_DRAM_example.config-test-1-2021-05-28-17h28m52s/sim.out
│     ├── time: 26282232800 | latency: 58.08 | file: simulation-2/429.mcf/instance-21-2D_DRAM_example.config-test-1-2021-09-26-19h44m34s/sim.out
│     ├── time: 25732166400 | latency: 56.55 | file: simulation-2/429.mcf/instance-1-2D_DRAM_example.config-test-1-2021-09-26-19h44m34s/sim.out
│     ├── time: 26360968900 | latency: 58.22 | file: simulation-2/429.mcf/instance-11-2D_DRAM_example.config-test-1-2021-09-26-19h44m38s/sim.out
│     ├── time: 26169338700 | latency: 57.75 | file: simulation-2/429.mcf/instance-16-2D_DRAM_example.config-test-1-2021-09-26-19h44m38s/sim.out
│     └── time: 26081109200 | latency: 57.44 | file: simulation-2/429.mcf/instance-6-2D_DRAM_example.config-test-1-2021-09-26-19h44m41s/sim.out
│
├──── TIME
│     ├── list: [25761885800, 25888948800, 26148418400, 25988647600, 26243840600, 26282232800, 25732166400, 26360968900, 26169338700, 26081109200]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 26065755720.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [56.69, 57.08, 57.75, 57.31, 57.98, 58.08, 56.55, 58.22, 57.75, 57.44]
      ├── mean: 57.48
      └── err : 0.68

BENCHMARK: mcf | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 26499425600 | latency: 58.57 | file: simulation-1/429.mcf/instance-12-3D_DRAM_example.config-test-1-2021-05-28-10h12m17s/sim.out
│     ├── time: 27317640400 | latency: 60.72 | file: simulation-1/429.mcf/instance-17-3D_DRAM_example.config-test-1-2021-05-28-21h47m58s/sim.out
│     ├── time: 26704943900 | latency: 59.15 | file: simulation-1/429.mcf/instance-2-3D_DRAM_example.config-test-1-2021-05-28-16h41m26s/sim.out
│     ├── time: 26868157200 | latency: 59.55 | file: simulation-1/429.mcf/instance-22-3D_DRAM_example.config-test-1-2021-05-29-02h48m37s/sim.out
│     ├── time: 27329044000 | latency: 60.76 | file: simulation-1/429.mcf/instance-7-3D_DRAM_example.config-test-1-2021-05-29-00h33m34s/sim.out
│     ├── time: 27051961900 | latency: 59.87 | file: simulation-2/429.mcf/instance-12-3D_DRAM_example.config-test-1-2021-09-26-19h44m43s/sim.out
│     ├── time: 28111844600 | latency: 62.61 | file: simulation-2/429.mcf/instance-22-3D_DRAM_example.config-test-1-2021-09-26-19h44m41s/sim.out
│     ├── time: 28341936200 | latency: 63.14 | file: simulation-2/429.mcf/instance-17-3D_DRAM_example.config-test-1-2021-09-26-19h44m39s/sim.out
│     ├── time: 28997011800 | latency: 64.98 | file: simulation-2/429.mcf/instance-2-3D_DRAM_example.config-test-1-2021-09-26-19h44m39s/sim.out
│     └── time: 28727030800 | latency: 64.21 | file: simulation-2/429.mcf/instance-7-3D_DRAM_example.config-test-1-2021-09-26-19h44m44s/sim.out
│
├──── TIME
│     ├── list: [26499425600, 27317640400, 26704943900, 26868157200, 27329044000, 27051961900, 28111844600, 28341936200, 28997011800, 28727030800]
│     ├── norm: [1.0286291075787628, 1.0551853847383714, 1.0212833331441569, 1.033842068796223, 1.0413507846103898, 1.0292870512888843, 1.0924787350978735, 1.075147742388179, 1.1080529062050772, 1.1014497343540894]
│     ├── mean: 27594899640.0
│     └── err : 0.038528242512019695
│
└──── LATENCY
      ├── list: [58.57, 60.72, 59.15, 59.55, 60.76, 59.87, 62.61, 63.14, 64.98, 64.21]
      ├── mean: 61.36
      └── err : 2.63

BENCHMARK: mcf | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 131447593900 | latency: 330.99 | file: simulation-1/429.mcf/instance-13-PCM_MLC_example.config-test-1-2021-06-06-06h05m07s/sim.out
│     ├── time: 131789205800 | latency: 331.93 | file: simulation-1/429.mcf/instance-18-PCM_MLC_example.config-test-1-2021-06-05-12h41m40s/sim.out
│     ├── time: 131575686900 | latency: 331.31 | file: simulation-1/429.mcf/instance-23-PCM_MLC_example.config-test-1-2021-06-06-10h19m34s/sim.out
│     ├── time: 131327346900 | latency: 330.67 | file: simulation-1/429.mcf/instance-3-PCM_MLC_example.config-test-1-2021-06-06-06h28m49s/sim.out
│     ├── time: 131302120700 | latency: 330.51 | file: simulation-1/429.mcf/instance-8-PCM_MLC_example.config-test-1-2021-06-06-10h03m23s/sim.out
│     ├── time: 66046289600 | latency: 162.31 | file: simulation-2/429.mcf/instance-13-PCM_MLC_example.config-test-1-2021-09-26-19h44m41s/sim.out
│     ├── time: 65891946000 | latency: 161.94 | file: simulation-2/429.mcf/instance-23-PCM_MLC_example.config-test-1-2021-09-26-19h44m42s/sim.out
│     ├── time: 66015329800 | latency: 162.09 | file: simulation-2/429.mcf/instance-3-PCM_MLC_example.config-test-1-2021-09-26-19h44m35s/sim.out
│     ├── time: 66216666400 | latency: 162.71 | file: simulation-2/429.mcf/instance-18-PCM_MLC_example.config-test-1-2021-09-26-19h44m37s/sim.out
│     └── time: 66392430400 | latency: 163.17 | file: simulation-2/429.mcf/instance-8-PCM_MLC_example.config-test-1-2021-09-26-19h44m36s/sim.out
│
├──── TIME
│     ├── list: [131447593900, 131789205800, 131575686900, 131327346900, 131302120700, 66046289600, 65891946000, 66015329800, 66216666400, 66392430400]
│     ├── norm: [5.102405736927846, 5.090558400733521, 5.031879362156757, 5.053258211866323, 5.00315951088348, 2.5129634191505983, 2.5606839694616617, 2.5042831335383884, 2.5303148527784542, 2.5456137578688565]
│     ├── mean: 98800461640.0
│     └── err : 1.5243429672023536
│
└──── LATENCY
      ├── list: [330.99, 331.93, 331.31, 330.67, 330.51, 162.31, 161.94, 162.09, 162.71, 163.17]
      ├── mean: 246.76
      └── err : 101.33

BENCHMARK: mcf | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 17703127600 | latency: 35.92 | file: simulation-1/429.mcf/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-07h36m06s/sim.out
│     ├── time: 17724518400 | latency: 35.94 | file: simulation-1/429.mcf/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-17h54m57s/sim.out
│     ├── time: 17807237900 | latency: 36.23 | file: simulation-1/429.mcf/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-08h57m54s/sim.out
│     ├── time: 17712872900 | latency: 35.89 | file: simulation-1/429.mcf/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-04h03m59s/sim.out
│     ├── time: 17709302900 | latency: 35.91 | file: simulation-1/429.mcf/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-27-15h03m05s/sim.out
│     ├── time: 17230381000 | latency: 34.74 | file: simulation-2/429.mcf/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-26-19h44m40s/sim.out
│     ├── time: 17361354600 | latency: 35.09 | file: simulation-2/429.mcf/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-26-19h44m36s/sim.out
│     ├── time: 17391553300 | latency: 35.16 | file: simulation-2/429.mcf/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-26-19h44m38s/sim.out
│     ├── time: 17330578400 | latency: 34.98 | file: simulation-2/429.mcf/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-26-19h44m42s/sim.out
│     └── time: 17363369300 | latency: 35.07 | file: simulation-2/429.mcf/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-26-19h44m42s/sim.out
│
├──── TIME
│     ├── list: [17703127600, 17724518400, 17807237900, 17712872900, 17709302900, 17230381000, 17361354600, 17391553300, 17330578400, 17363369300]
│     ├── norm: [0.6871829080152199, 0.6846364654249693, 0.6810063089704882, 0.681561933218872, 0.6747984477546324, 0.6555904565307709, 0.674694634339066, 0.6597463608403256, 0.662247472076931, 0.665745048143888]
│     ├── mean: 17533429630.0
│     └── err : 0.013098466232579487
│
└──── LATENCY
      ├── list: [35.92, 35.94, 36.23, 35.89, 35.91, 34.74, 35.09, 35.16, 34.98, 35.07]
      ├── mean: 35.49
      └── err : 0.62

BENCHMARK: mcf | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 20736416200 | latency: 43.86 | file: simulation-1/429.mcf/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-27-08h57m55s/sim.out
│     ├── time: 20904228100 | latency: 44.22 | file: simulation-1/429.mcf/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-27-14h56m45s/sim.out
│     ├── time: 21140806900 | latency: 44.88 | file: simulation-1/429.mcf/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-27-17h35m55s/sim.out
│     ├── time: 21015099100 | latency: 44.49 | file: simulation-1/429.mcf/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-27-08h53m35s/sim.out
│     ├── time: 20756221800 | latency: 43.89 | file: simulation-1/429.mcf/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-27-15h55m00s/sim.out
│     ├── time: 19786227000 | latency: 41.40 | file: simulation-2/429.mcf/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-26-19h44m43s/sim.out
│     ├── time: 19510793300 | latency: 40.68 | file: simulation-2/429.mcf/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-26-19h44m39s/sim.out
│     ├── time: 19359696200 | latency: 40.29 | file: simulation-2/429.mcf/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-26-19h44m43s/sim.out
│     ├── time: 19452705700 | latency: 40.52 | file: simulation-2/429.mcf/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-26-19h44m42s/sim.out
│     └── time: 19433928600 | latency: 40.46 | file: simulation-2/429.mcf/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-26-19h44m37s/sim.out
│
├──── TIME
│     ├── list: [20736416200, 20904228100, 21140806900, 21015099100, 20756221800, 19786227000, 19510793300, 19359696200, 19452705700, 19433928600]
│     ├── norm: [0.8049261750861422, 0.8074575859178956, 0.8084927576346262, 0.8086261133495842, 0.7908987909338239, 0.7528366083113, 0.7582258328626384, 0.734407611246793, 0.743339597649061, 0.7451342828624788]
│     ├── mean: 20209612290.0
│     └── err : 0.036581738832631605
│
└──── LATENCY
      ├── list: [43.86, 44.22, 44.88, 44.49, 43.89, 41.4, 40.68, 40.29, 40.52, 40.46]
      ├── mean: 42.47
      └── err : 2.28

BENCHMARK: omnetpp | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 1249434100 | latency: 67.00 | file: simulation-1/471.omnetpp/instance-1-2D_DRAM_example.config-test-1-2021-05-23-10h47m44s/sim.out
│     ├── time: 1273053800 | latency: 69.00 | file: simulation-1/471.omnetpp/instance-11-2D_DRAM_example.config-test-1-2021-05-23-06h17m37s/sim.out
│     ├── time: 1283895600 | latency: 68.00 | file: simulation-1/471.omnetpp/instance-16-2D_DRAM_example.config-test-1-2021-05-23-19h23m57s/sim.out
│     ├── time: 1251519800 | latency: 67.00 | file: simulation-1/471.omnetpp/instance-21-2D_DRAM_example.config-test-1-2021-05-23-09h31m34s/sim.out
│     ├── time: 1243688500 | latency: 69.00 | file: simulation-1/471.omnetpp/instance-6-2D_DRAM_example.config-test-1-2021-05-23-19h47m36s/sim.out
│     ├── time: 1257001000 | latency: 67.50 | file: simulation-2/471.omnetpp/instance-1-2D_DRAM_example.config-test-1-2021-09-06-20h38m41s/sim.out
│     ├── time: 1292514400 | latency: 69.00 | file: simulation-2/471.omnetpp/instance-11-2D_DRAM_example.config-test-1-2021-09-07-02h18m25s/sim.out
│     ├── time: 1237703100 | latency: 69.00 | file: simulation-2/471.omnetpp/instance-16-2D_DRAM_example.config-test-1-2021-09-07-01h38m30s/sim.out
│     ├── time: 1238761100 | latency: 69.00 | file: simulation-2/471.omnetpp/instance-21-2D_DRAM_example.config-test-1-2021-09-07-02h37m00s/sim.out
│     └── time: 1260233900 | latency: 69.00 | file: simulation-2/471.omnetpp/instance-6-2D_DRAM_example.config-test-1-2021-09-06-15h27m43s/sim.out
│
├──── TIME
│     ├── list: [1249434100, 1273053800, 1283895600, 1251519800, 1243688500, 1257001000, 1292514400, 1237703100, 1238761100, 1260233900]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 1258780530.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [67.0, 69.0, 68.0, 67.0, 69.0, 67.5, 69.0, 69.0, 69.0, 69.0]
      ├── mean: 68.35
      └── err : 1.05

BENCHMARK: omnetpp | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 1246122100 | latency: 77.55 | file: simulation-1/471.omnetpp/instance-22-3D_DRAM_example.config-test-1-2021-05-24-02h04m49s/sim.out
│     ├── time: 1241801400 | latency: 76.00 | file: simulation-1/471.omnetpp/instance-12-3D_DRAM_example.config-test-1-2021-05-23-16h25m38s/sim.out
│     ├── time: 1250569500 | latency: 79.00 | file: simulation-1/471.omnetpp/instance-17-3D_DRAM_example.config-test-1-2021-05-23-23h59m57s/sim.out
│     ├── time: 1247803000 | latency: 76.00 | file: simulation-1/471.omnetpp/instance-2-3D_DRAM_example.config-test-1-2021-05-23-23h11m37s/sim.out
│     ├── time: 1260834900 | latency: 80.00 | file: simulation-1/471.omnetpp/instance-7-3D_DRAM_example.config-test-1-2021-05-24-01h16m17s/sim.out
│     ├── time: 1282352400 | latency: 76.00 | file: simulation-2/471.omnetpp/instance-2-3D_DRAM_example.config-test-1-2021-09-07-10h46m18s/sim.out
│     ├── time: 1242821000 | latency: 78.00 | file: simulation-2/471.omnetpp/instance-12-3D_DRAM_example.config-test-1-2021-09-07-11h14m58s/sim.out
│     ├── time: 1248252400 | latency: 79.00 | file: simulation-2/471.omnetpp/instance-17-3D_DRAM_example.config-test-1-2021-09-07-09h36m34s/sim.out
│     ├── time: 1247143800 | latency: 78.59 | file: simulation-2/471.omnetpp/instance-22-3D_DRAM_example.config-test-1-2021-09-07-12h02m34s/sim.out
│     └── time: 1256238800 | latency: 79.00 | file: simulation-2/471.omnetpp/instance-7-3D_DRAM_example.config-test-1-2021-09-07-07h02m03s/sim.out
│
├──── TIME
│     ├── list: [1246122100, 1241801400, 1250569500, 1247803000, 1260834900, 1282352400, 1242821000, 1248252400, 1247143800, 1256238800]
│     ├── norm: [0.9973491999297922, 0.9754508411192049, 0.9740429829341264, 0.9970301708370894, 1.013786731967048, 1.0201681621573888, 0.9615529235109489, 1.0085232880163264, 1.0067670029354328, 0.996829874200337]
│     ├── mean: 1252393930.0
│     └── err : 0.022263341915532475
│
└──── LATENCY
      ├── list: [77.55, 76.0, 79.0, 76.0, 80.0, 76.0, 78.0, 79.0, 78.59, 79.0]
      ├── mean: 77.91
      └── err : 1.74

BENCHMARK: omnetpp | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 1366267700 | latency: 420.00 | file: simulation-1/471.omnetpp/instance-13-PCM_MLC_example.config-test-1-2021-05-28-14h50m54s/sim.out
│     ├── time: 1351253500 | latency: 422.00 | file: simulation-1/471.omnetpp/instance-18-PCM_MLC_example.config-test-1-2021-05-28-15h55m21s/sim.out
│     ├── time: 1380429500 | latency: 421.00 | file: simulation-1/471.omnetpp/instance-23-PCM_MLC_example.config-test-1-2021-05-28-15h16m26s/sim.out
│     ├── time: 1383242700 | latency: 419.00 | file: simulation-1/471.omnetpp/instance-3-PCM_MLC_example.config-test-1-2021-05-28-14h18m06s/sim.out
│     ├── time: 1798410600 | latency: 419.00 | file: simulation-1/471.omnetpp/instance-8-PCM_MLC_example.config-test-1-2021-05-28-19h53m10s/sim.out
│     ├── time: 1317362200 | latency: 420.00 | file: simulation-2/471.omnetpp/instance-13-PCM_MLC_example.config-test-1-2021-09-12-01h54m24s/sim.out
│     ├── time: 1318975000 | latency: 418.00 | file: simulation-2/471.omnetpp/instance-18-PCM_MLC_example.config-test-1-2021-09-11-22h16m15s/sim.out
│     ├── time: 1306426300 | latency: 421.00 | file: simulation-2/471.omnetpp/instance-23-PCM_MLC_example.config-test-1-2021-09-11-21h23m35s/sim.out
│     ├── time: 1308289800 | latency: 417.00 | file: simulation-2/471.omnetpp/instance-3-PCM_MLC_example.config-test-1-2021-09-12-06h06m09s/sim.out
│     └── time: 1401754000 | latency: 418.00 | file: simulation-2/471.omnetpp/instance-8-PCM_MLC_example.config-test-1-2021-09-11-20h28m15s/sim.out
│
├──── TIME
│     ├── list: [1366267700, 1351253500, 1380429500, 1383242700, 1798410600, 1317362200, 1318975000, 1306426300, 1308289800, 1401754000]
│     ├── norm: [1.0935092134911317, 1.0614268619283804, 1.075188278548505, 1.105250352411524, 1.4460297735325205, 1.048020009530621, 1.020472189710227, 1.055524786194686, 1.05612761007752, 1.1122966934947551]
│     ├── mean: 1393241130.0
│     └── err : 0.13207947118901253
│
└──── LATENCY
      ├── list: [420.0, 422.0, 421.0, 419.0, 419.0, 420.0, 418.0, 421.0, 417.0, 418.0]
      ├── mean: 419.5
      └── err : 1.8

BENCHMARK: omnetpp | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 1235875600 | latency: 40.00 | file: simulation-1/471.omnetpp/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-22-18h38m57s/sim.out
│     ├── time: 1239528000 | latency: 40.00 | file: simulation-1/471.omnetpp/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-23-05h57m43s/sim.out
│     ├── time: 1330772900 | latency: 40.00 | file: simulation-1/471.omnetpp/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-22-18h06m07s/sim.out
│     ├── time: 1251670000 | latency: 40.00 | file: simulation-1/471.omnetpp/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-22-16h45m30s/sim.out
│     ├── time: 1232776000 | latency: 40.00 | file: simulation-1/471.omnetpp/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-23-03h36m02s/sim.out
│     ├── time: 1240567000 | latency: 40.00 | file: simulation-2/471.omnetpp/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-06h07m02s/sim.out
│     ├── time: 1241292700 | latency: 40.00 | file: simulation-2/471.omnetpp/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-05h05m15s/sim.out
│     ├── time: 1239476500 | latency: 39.00 | file: simulation-2/471.omnetpp/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-05h09m20s/sim.out
│     ├── time: 1238247400 | latency: 40.00 | file: simulation-2/471.omnetpp/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-00h41m22s/sim.out
│     └── time: 1231860600 | latency: 40.00 | file: simulation-2/471.omnetpp/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-06-14h08m57s/sim.out
│
├──── TIME
│     ├── list: [1235875600, 1239528000, 1330772900, 1251670000, 1232776000, 1240567000, 1241292700, 1239476500, 1238247400, 1231860600]
│     ├── norm: [0.9891482872125869, 0.9736650564178827, 1.0365117693370085, 1.0001200140820785, 0.9912256967882231, 0.9869260247207441, 0.9603704995472391, 1.0014328153496586, 0.9995853114858063, 0.9774856873791444]
│     ├── mean: 1248206670.0
│     └── err : 0.023977400983570818
│
└──── LATENCY
      ├── list: [40.0, 40.0, 40.0, 40.0, 40.0, 40.0, 40.0, 39.0, 40.0, 40.0]
      ├── mean: 39.9
      └── err : 0.3

BENCHMARK: omnetpp | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 1268804300 | latency: 51.00 | file: simulation-1/471.omnetpp/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-22-17h29m59s/sim.out
│     ├── time: 1244808500 | latency: 51.00 | file: simulation-1/471.omnetpp/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-23-03h42m47s/sim.out
│     ├── time: 1237545900 | latency: 51.90 | file: simulation-1/471.omnetpp/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-23-04h27m05s/sim.out
│     ├── time: 1242705300 | latency: 52.00 | file: simulation-1/471.omnetpp/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-22-19h13m09s/sim.out
│     ├── time: 1236161800 | latency: 51.00 | file: simulation-1/471.omnetpp/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-23-02h57m00s/sim.out
│     ├── time: 1275819200 | latency: 52.00 | file: simulation-2/471.omnetpp/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-06-00h26m59s/sim.out
│     ├── time: 1242191700 | latency: 51.00 | file: simulation-2/471.omnetpp/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-06-08h08m05s/sim.out
│     ├── time: 1238274700 | latency: 52.00 | file: simulation-2/471.omnetpp/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-05-23h34m24s/sim.out
│     ├── time: 1243235900 | latency: 52.00 | file: simulation-2/471.omnetpp/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-06-13h28m14s/sim.out
│     └── time: 1253680500 | latency: 50.00 | file: simulation-2/471.omnetpp/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-06-07h23m15s/sim.out
│
├──── TIME
│     ├── list: [1268804300, 1244808500, 1237545900, 1242705300, 1236161800, 1275819200, 1242191700, 1238274700, 1243235900, 1253680500]
│     ├── norm: [1.0155031785990154, 0.9778129565301954, 0.9638991675024045, 0.9929569632058558, 0.9939480826589616, 1.0149707120360285, 0.9610660430553036, 1.0004618231949165, 1.0036123187917347, 0.9947998542175385]
│     ├── mean: 1248322780.0
│     └── err : 0.022276165164801687
│
└──── LATENCY
      ├── list: [51.0, 51.0, 51.9, 52.0, 51.0, 52.0, 51.0, 52.0, 52.0, 50.0]
      ├── mean: 51.39
      └── err : 0.79

BENCHMARK: sjeng | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 12036295800 | latency: 58.37 | file: simulation-1/458.sjeng/instance-1-2D_DRAM_example.config-test-1-2021-05-26-21h54m00s/sim.out
│     ├── time: 12035227100 | latency: 59.67 | file: simulation-1/458.sjeng/instance-11-2D_DRAM_example.config-test-1-2021-05-26-18h08m14s/sim.out
│     ├── time: 12074656200 | latency: 58.78 | file: simulation-1/458.sjeng/instance-16-2D_DRAM_example.config-test-1-2021-05-27-06h56m22s/sim.out
│     ├── time: 12024171000 | latency: 58.48 | file: simulation-1/458.sjeng/instance-21-2D_DRAM_example.config-test-1-2021-05-26-21h12m58s/sim.out
│     ├── time: 12043669300 | latency: 60.01 | file: simulation-1/458.sjeng/instance-6-2D_DRAM_example.config-test-1-2021-05-27-04h50m30s/sim.out
│     ├── time: 12035554800 | latency: 59.00 | file: simulation-2/458.sjeng/instance-1-2D_DRAM_example.config-test-1-2021-09-10-08h23m48s/sim.out
│     ├── time: 12031303200 | latency: 59.74 | file: simulation-2/458.sjeng/instance-11-2D_DRAM_example.config-test-1-2021-09-10-15h08m22s/sim.out
│     ├── time: 12057350800 | latency: 59.70 | file: simulation-2/458.sjeng/instance-16-2D_DRAM_example.config-test-1-2021-09-10-13h47m03s/sim.out
│     ├── time: 12045397000 | latency: 60.00 | file: simulation-2/458.sjeng/instance-21-2D_DRAM_example.config-test-1-2021-09-10-12h59m14s/sim.out
│     └── time: 12037815800 | latency: 60.00 | file: simulation-2/458.sjeng/instance-6-2D_DRAM_example.config-test-1-2021-09-10-01h42m16s/sim.out
│
├──── TIME
│     ├── list: [12036295800, 12035227100, 12074656200, 12024171000, 12043669300, 12035554800, 12031303200, 12057350800, 12045397000, 12037815800]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 12042144100.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [58.37, 59.67, 58.78, 58.48, 60.01, 59.0, 59.74, 59.7, 60.0, 60.0]
      ├── mean: 59.38
      └── err : 0.76

BENCHMARK: sjeng | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 12055592600 | latency: 62.00 | file: simulation-1/458.sjeng/instance-22-3D_DRAM_example.config-test-1-2021-05-27-15h18m40s/sim.out
│     ├── time: 12073566400 | latency: 60.90 | file: simulation-1/458.sjeng/instance-12-3D_DRAM_example.config-test-1-2021-05-27-03h06m07s/sim.out
│     ├── time: 12053109400 | latency: 62.82 | file: simulation-1/458.sjeng/instance-17-3D_DRAM_example.config-test-1-2021-05-27-10h37m17s/sim.out
│     ├── time: 12050084500 | latency: 61.26 | file: simulation-1/458.sjeng/instance-2-3D_DRAM_example.config-test-1-2021-05-27-11h05m57s/sim.out
│     ├── time: 12168544500 | latency: 62.91 | file: simulation-1/458.sjeng/instance-7-3D_DRAM_example.config-test-1-2021-05-27-13h48m19s/sim.out
│     ├── time: 12071379600 | latency: 61.32 | file: simulation-2/458.sjeng/instance-2-3D_DRAM_example.config-test-1-2021-09-10-21h54m39s/sim.out
│     ├── time: 12063882200 | latency: 61.93 | file: simulation-2/458.sjeng/instance-12-3D_DRAM_example.config-test-1-2021-09-11-00h13m02s/sim.out
│     ├── time: 12067494000 | latency: 62.64 | file: simulation-2/458.sjeng/instance-17-3D_DRAM_example.config-test-1-2021-09-10-20h03m20s/sim.out
│     ├── time: 12073826200 | latency: 61.69 | file: simulation-2/458.sjeng/instance-22-3D_DRAM_example.config-test-1-2021-09-11-02h08m55s/sim.out
│     └── time: 12067939300 | latency: 62.79 | file: simulation-2/458.sjeng/instance-7-3D_DRAM_example.config-test-1-2021-09-10-16h13m39s/sim.out
│
├──── TIME
│     ├── list: [12055592600, 12073566400, 12053109400, 12050084500, 12168544500, 12071379600, 12063882200, 12067494000, 12073826200, 12067939300]
│     ├── norm: [1.0016032174948708, 1.003185590074989, 0.9982155351139521, 1.0021551173881342, 1.0103685344465578, 1.0029765806890762, 1.0027078529614315, 1.0008412461550011, 1.0023601712753842, 1.0025024057935825]
│     ├── mean: 12074541870.0
│     └── err : 0.0035841752904093305
│
└──── LATENCY
      ├── list: [62.0, 60.9, 62.82, 61.26, 62.91, 61.32, 61.93, 62.64, 61.69, 62.79]
      ├── mean: 62.03
      └── err : 0.86

BENCHMARK: sjeng | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 14538553400 | latency: 360.90 | file: simulation-1/458.sjeng/instance-13-PCM_MLC_example.config-test-1-2021-06-04-04h06m02s/sim.out
│     ├── time: 14556355100 | latency: 362.09 | file: simulation-1/458.sjeng/instance-18-PCM_MLC_example.config-test-1-2021-06-03-03h56m44s/sim.out
│     ├── time: 14560830700 | latency: 361.23 | file: simulation-1/458.sjeng/instance-23-PCM_MLC_example.config-test-1-2021-06-04-04h45m57s/sim.out
│     ├── time: 14540905000 | latency: 360.16 | file: simulation-1/458.sjeng/instance-3-PCM_MLC_example.config-test-1-2021-06-03-23h46m54s/sim.out
│     ├── time: 14560519200 | latency: 360.21 | file: simulation-1/458.sjeng/instance-8-PCM_MLC_example.config-test-1-2021-06-04-04h59m20s/sim.out
│     ├── time: 14509110600 | latency: 361.07 | file: simulation-2/458.sjeng/instance-13-PCM_MLC_example.config-test-1-2021-09-18-11h01m45s/sim.out
│     ├── time: 14541197000 | latency: 360.13 | file: simulation-2/458.sjeng/instance-18-PCM_MLC_example.config-test-1-2021-09-18-10h10m21s/sim.out
│     ├── time: 14609436100 | latency: 361.92 | file: simulation-2/458.sjeng/instance-23-PCM_MLC_example.config-test-1-2021-09-18-09h27m42s/sim.out
│     ├── time: 14513438800 | latency: 359.07 | file: simulation-2/458.sjeng/instance-3-PCM_MLC_example.config-test-1-2021-09-17-16h46m42s/sim.out
│     └── time: 14468157500 | latency: 360.29 | file: simulation-2/458.sjeng/instance-8-PCM_MLC_example.config-test-1-2021-09-17-09h22m45s/sim.out
│
├──── TIME
│     ├── list: [14538553400, 14556355100, 14560830700, 14540905000, 14560519200, 14509110600, 14541197000, 14609436100, 14513438800, 14468157500]
│     ├── norm: [1.2078926641201357, 1.2094790550317076, 1.205900230931627, 1.2093062382429525, 1.2089770017182389, 1.2055207126803993, 1.2086136271588601, 1.2116621919966035, 1.204895015083355, 1.2018922485921408]
│     ├── mean: 14539850340.0
│     └── err : 0.0033264625513020896
│
└──── LATENCY
      ├── list: [360.9, 362.09, 361.23, 360.16, 360.21, 361.07, 360.13, 361.92, 359.07, 360.29]
      ├── mean: 360.71
      └── err : 1.08

BENCHMARK: sjeng | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 11907165100 | latency: 37.00 | file: simulation-1/458.sjeng/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-03h32m17s/sim.out
│     ├── time: 11860821900 | latency: 36.00 | file: simulation-1/458.sjeng/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-13h56m45s/sim.out
│     ├── time: 11882357900 | latency: 37.00 | file: simulation-1/458.sjeng/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-05h18m54s/sim.out
│     ├── time: 11870328100 | latency: 36.94 | file: simulation-1/458.sjeng/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-00h09m29s/sim.out
│     ├── time: 11851973900 | latency: 36.65 | file: simulation-1/458.sjeng/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-26-08h59m23s/sim.out
│     ├── time: 11872524000 | latency: 37.00 | file: simulation-2/458.sjeng/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-07h41m19s/sim.out
│     ├── time: 11873001300 | latency: 37.00 | file: simulation-2/458.sjeng/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-15h43m47s/sim.out
│     ├── time: 11841056700 | latency: 36.00 | file: simulation-2/458.sjeng/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-13h21m13s/sim.out
│     ├── time: 11861521900 | latency: 37.00 | file: simulation-2/458.sjeng/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-09-09h33m22s/sim.out
│     └── time: 11852754600 | latency: 37.00 | file: simulation-2/458.sjeng/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-10-00h09m05s/sim.out
│
├──── TIME
│     ├── list: [11907165100, 11860821900, 11882357900, 11870328100, 11851973900, 11872524000, 11873001300, 11841056700, 11861521900, 11852754600]
│     ├── norm: [0.9892715581150806, 0.9855087736566267, 0.9840742215086836, 0.9872055295953459, 0.9840833059074446, 0.9864542347478655, 0.9868424976606025, 0.9820612252568781, 0.9847348244312745, 0.9846266795343388]
│     ├── mean: 11867350540.0
│     └── err : 0.002371048931187336
│
└──── LATENCY
      ├── list: [37.0, 36.0, 37.0, 36.94, 36.65, 37.0, 37.0, 36.0, 37.0, 37.0]
      ├── mean: 36.76
      └── err : 0.49

BENCHMARK: sjeng | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 11944593400 | latency: 45.00 | file: simulation-1/458.sjeng/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-26-04h58m12s/sim.out
│     ├── time: 11925979000 | latency: 46.00 | file: simulation-1/458.sjeng/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-26-10h10m19s/sim.out
│     ├── time: 11924339300 | latency: 47.00 | file: simulation-1/458.sjeng/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-26-12h14m30s/sim.out
│     ├── time: 11934319300 | latency: 46.99 | file: simulation-1/458.sjeng/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-26-05h19m04s/sim.out
│     ├── time: 11913069900 | latency: 46.00 | file: simulation-1/458.sjeng/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-26-10h48m54s/sim.out
│     ├── time: 11921658100 | latency: 47.00 | file: simulation-2/458.sjeng/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-09-10h28m10s/sim.out
│     ├── time: 11965152700 | latency: 46.00 | file: simulation-2/458.sjeng/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-09-16h01m40s/sim.out
│     ├── time: 11942582000 | latency: 46.00 | file: simulation-2/458.sjeng/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-09-06h39m11s/sim.out
│     ├── time: 11965635300 | latency: 46.00 | file: simulation-2/458.sjeng/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-09-20h28m22s/sim.out
│     └── time: 11924806800 | latency: 46.00 | file: simulation-2/458.sjeng/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-09-13h00m22s/sim.out
│
├──── TIME
│     ├── list: [11944593400, 11925979000, 11924339300, 11934319300, 11913069900, 11921658100, 11965152700, 11942582000, 11965635300, 11924806800]
│     ├── norm: [0.992381177604492, 0.9909226390917044, 0.9875510409977553, 0.9925274099977454, 0.989156178507824, 0.9905366473010451, 0.9945018009354132, 0.990481424825095, 0.993378242327754, 0.9906121673667743]
│     ├── mean: 11936213580.0
│     └── err : 0.002410001174191434
│
└──── LATENCY
      ├── list: [45.0, 46.0, 47.0, 46.99, 46.0, 47.0, 46.0, 46.0, 46.0, 46.0]
      ├── mean: 46.2
      └── err : 0.8

BENCHMARK: specrand | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 42518800 | latency: 37.40 | file: simulation-1/999.specrand/instance-1-2D_DRAM_example.config-test-1-2021-05-20-03h29m01s/sim.out
│     ├── time: 42519000 | latency: 37.49 | file: simulation-1/999.specrand/instance-11-2D_DRAM_example.config-test-1-2021-05-20-03h29m05s/sim.out
│     ├── time: 42523700 | latency: 39.87 | file: simulation-1/999.specrand/instance-16-2D_DRAM_example.config-test-1-2021-05-20-03h29m11s/sim.out
│     ├── time: 42518000 | latency: 37.54 | file: simulation-1/999.specrand/instance-21-2D_DRAM_example.config-test-1-2021-05-20-03h29m08s/sim.out
│     ├── time: 42525000 | latency: 40.37 | file: simulation-1/999.specrand/instance-6-2D_DRAM_example.config-test-1-2021-05-20-03h29m03s/sim.out
│     ├── time: 42527400 | latency: 41.46 | file: simulation-2/999.specrand/instance-21-2D_DRAM_example.config-test-1-2021-09-03-12h06m40s/sim.out
│     ├── time: 42520000 | latency: 38.29 | file: simulation-2/999.specrand/instance-1-2D_DRAM_example.config-test-1-2021-09-03-12h06m33s/sim.out
│     ├── time: 42518600 | latency: 37.95 | file: simulation-2/999.specrand/instance-11-2D_DRAM_example.config-test-1-2021-09-03-12h06m35s/sim.out
│     ├── time: 42520500 | latency: 38.28 | file: simulation-2/999.specrand/instance-16-2D_DRAM_example.config-test-1-2021-09-03-12h06m40s/sim.out
│     └── time: 42521000 | latency: 38.65 | file: simulation-2/999.specrand/instance-6-2D_DRAM_example.config-test-1-2021-09-03-12h06m42s/sim.out
│
├──── TIME
│     ├── list: [42518800, 42519000, 42523700, 42518000, 42525000, 42527400, 42520000, 42518600, 42520500, 42521000]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 42521200.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [37.4, 37.49, 39.87, 37.54, 40.37, 41.46, 38.29, 37.95, 38.28, 38.65]
      ├── mean: 38.73
      └── err : 1.61

BENCHMARK: specrand | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 42501500 | latency: 30.19 | file: simulation-1/999.specrand/instance-12-3D_DRAM_example.config-test-1-2021-05-20-03h29m03s/sim.out
│     ├── time: 42505900 | latency: 32.09 | file: simulation-1/999.specrand/instance-17-3D_DRAM_example.config-test-1-2021-05-20-03h29m04s/sim.out
│     ├── time: 42502600 | latency: 30.82 | file: simulation-1/999.specrand/instance-2-3D_DRAM_example.config-test-1-2021-05-20-03h29m06s/sim.out
│     ├── time: 42510000 | latency: 33.54 | file: simulation-1/999.specrand/instance-22-3D_DRAM_example.config-test-1-2021-05-20-03h29m05s/sim.out
│     ├── time: 42505100 | latency: 31.85 | file: simulation-1/999.specrand/instance-7-3D_DRAM_example.config-test-1-2021-05-20-03h29m10s/sim.out
│     ├── time: 42501900 | latency: 30.58 | file: simulation-2/999.specrand/instance-12-3D_DRAM_example.config-test-1-2021-09-03-12h06m37s/sim.out
│     ├── time: 42504700 | latency: 31.64 | file: simulation-2/999.specrand/instance-17-3D_DRAM_example.config-test-1-2021-09-03-12h06m37s/sim.out
│     ├── time: 42500400 | latency: 29.85 | file: simulation-2/999.specrand/instance-2-3D_DRAM_example.config-test-1-2021-09-03-12h06m35s/sim.out
│     ├── time: 42511000 | latency: 34.29 | file: simulation-2/999.specrand/instance-22-3D_DRAM_example.config-test-1-2021-09-03-12h06m34s/sim.out
│     └── time: 42502600 | latency: 30.84 | file: simulation-2/999.specrand/instance-7-3D_DRAM_example.config-test-1-2021-09-03-12h06m37s/sim.out
│
├──── TIME
│     ├── list: [42501500, 42505900, 42502600, 42510000, 42505100, 42501900, 42504700, 42500400, 42511000, 42502600]
│     ├── norm: [0.9995931211605219, 0.9996919024436134, 0.9995038061128265, 0.9998118443953149, 0.9995320399764844, 0.9994003865743026, 0.999640169332079, 0.9995719520398132, 0.9997765783563223, 0.9995672726417535]
│     ├── mean: 42504570.0
│     └── err : 0.00014671659942155912
│
└──── LATENCY
      ├── list: [30.19, 32.09, 30.82, 33.54, 31.85, 30.58, 31.64, 29.85, 34.29, 30.84]
      ├── mean: 31.57
      └── err : 1.67

BENCHMARK: specrand | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 42748800 | latency: 127.18 | file: simulation-1/999.specrand/instance-13-PCM_MLC_example.config-test-1-2021-05-20-03h29m10s/sim.out
│     ├── time: 42756800 | latency: 130.62 | file: simulation-1/999.specrand/instance-18-PCM_MLC_example.config-test-1-2021-05-20-03h29m05s/sim.out
│     ├── time: 42762600 | latency: 132.67 | file: simulation-1/999.specrand/instance-23-PCM_MLC_example.config-test-1-2021-05-20-03h29m04s/sim.out
│     ├── time: 42752300 | latency: 128.39 | file: simulation-1/999.specrand/instance-3-PCM_MLC_example.config-test-1-2021-05-20-03h29m02s/sim.out
│     ├── time: 42738600 | latency: 124.68 | file: simulation-1/999.specrand/instance-8-PCM_MLC_example.config-test-1-2021-05-20-03h29m02s/sim.out
│     ├── time: 42774100 | latency: 136.77 | file: simulation-2/999.specrand/instance-13-PCM_MLC_example.config-test-1-2021-09-03-12h06m43s/sim.out
│     ├── time: 42753300 | latency: 130.11 | file: simulation-2/999.specrand/instance-18-PCM_MLC_example.config-test-1-2021-09-03-12h06m39s/sim.out
│     ├── time: 42748100 | latency: 126.70 | file: simulation-2/999.specrand/instance-23-PCM_MLC_example.config-test-1-2021-09-03-12h06m36s/sim.out
│     ├── time: 42740000 | latency: 124.49 | file: simulation-2/999.specrand/instance-3-PCM_MLC_example.config-test-1-2021-09-03-12h06m42s/sim.out
│     └── time: 42767000 | latency: 133.31 | file: simulation-2/999.specrand/instance-8-PCM_MLC_example.config-test-1-2021-09-03-12h06m37s/sim.out
│
├──── TIME
│     ├── list: [42748800, 42756800, 42762600, 42752300, 42738600, 42774100, 42753300, 42748100, 42740000, 42767000]
│     ├── norm: [1.0054093718543327, 1.0055927938098261, 1.0056180435851068, 1.0055106072722142, 1.0050229276895943, 1.0058009659654716, 1.0054868297271873, 1.0053976377397187, 1.005162215872344, 1.0057853766374263]
│     ├── mean: 42754160.0
│     └── err : 0.00029061330113755446
│
└──── LATENCY
      ├── list: [127.18, 130.62, 132.67, 128.39, 124.68, 136.77, 130.11, 126.7, 124.49, 133.31]
      ├── mean: 129.49
      └── err : 4.66

BENCHMARK: specrand | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 42499100 | latency: 29.44 | file: simulation-1/999.specrand/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h29m06s/sim.out
│     ├── time: 42502000 | latency: 30.70 | file: simulation-1/999.specrand/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h29m06s/sim.out
│     ├── time: 42500900 | latency: 30.40 | file: simulation-1/999.specrand/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h29m11s/sim.out
│     ├── time: 42499800 | latency: 29.90 | file: simulation-1/999.specrand/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h29m02s/sim.out
│     ├── time: 42500800 | latency: 30.50 | file: simulation-1/999.specrand/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h29m06s/sim.out
│     ├── time: 42497900 | latency: 29.29 | file: simulation-2/999.specrand/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h06m41s/sim.out
│     ├── time: 42496400 | latency: 28.54 | file: simulation-2/999.specrand/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h06m36s/sim.out
│     ├── time: 42497900 | latency: 29.20 | file: simulation-2/999.specrand/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h06m40s/sim.out
│     ├── time: 42497600 | latency: 29.01 | file: simulation-2/999.specrand/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h06m38s/sim.out
│     └── time: 42499300 | latency: 29.74 | file: simulation-2/999.specrand/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h06m39s/sim.out
│
├──── TIME
│     ├── list: [42499100, 42502000, 42500900, 42499800, 42500800, 42497900, 42496400, 42497900, 42497600, 42499300]
│     ├── norm: [0.9995366755411724, 0.9996001787436205, 0.999463828406277, 0.9995719459993414, 0.9994309229864785, 0.9993063295663501, 0.999444967074318, 0.9995131542430842, 0.9994614362483978, 0.9994896639307637]
│     ├── mean: 42499170.0
│     └── err : 9.662429717316456e-05
│
└──── LATENCY
      ├── list: [29.44, 30.7, 30.4, 29.9, 30.5, 29.29, 28.54, 29.2, 29.01, 29.74]
      ├── mean: 29.67
      └── err : 0.83

BENCHMARK: specrand | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 42509500 | latency: 33.27 | file: simulation-1/999.specrand/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h29m08s/sim.out
│     ├── time: 42501900 | latency: 30.80 | file: simulation-1/999.specrand/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h29m05s/sim.out
│     ├── time: 42507700 | latency: 33.04 | file: simulation-1/999.specrand/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h29m11s/sim.out
│     ├── time: 42510200 | latency: 33.59 | file: simulation-1/999.specrand/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h29m10s/sim.out
│     ├── time: 42505200 | latency: 32.14 | file: simulation-1/999.specrand/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h29m07s/sim.out
│     ├── time: 42503100 | latency: 31.17 | file: simulation-2/999.specrand/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h06m38s/sim.out
│     ├── time: 42508000 | latency: 32.93 | file: simulation-2/999.specrand/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h06m43s/sim.out
│     ├── time: 42505800 | latency: 32.17 | file: simulation-2/999.specrand/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h06m40s/sim.out
│     ├── time: 42505600 | latency: 32.15 | file: simulation-2/999.specrand/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h06m38s/sim.out
│     └── time: 42504800 | latency: 31.82 | file: simulation-2/999.specrand/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h06m41s/sim.out
│
├──── TIME
│     ├── list: [42509500, 42501900, 42507700, 42510200, 42505200, 42503100, 42508000, 42505800, 42505600, 42504800]
│     ├── norm: [0.9997812732250204, 0.9995978268538771, 0.999623739232475, 0.9998165482854321, 0.9995343915343915, 0.9994286036766884, 0.9997177798682972, 0.9996989552807477, 0.9996495807904423, 0.9996190117824134]
│     ├── mean: 42506180.0
│     └── err : 0.00013519286938323827
│
└──── LATENCY
      ├── list: [33.27, 30.8, 33.04, 33.59, 32.14, 31.17, 32.93, 32.17, 32.15, 31.82]
      ├── mean: 32.31
      └── err : 1.06

BENCHMARK: xalancbmk | MEMORY: 2DRAM
│
├──── MEASURES (10)
│     ├── time: 336506200 | latency: 52.12 | file: simulation-1/483.xalancbmk/instance-21-2D_DRAM_example.config-test-1-2021-05-20-03h31m30s/sim.out
│     ├── time: 334672900 | latency: 52.56 | file: simulation-1/483.xalancbmk/instance-1-2D_DRAM_example.config-test-1-2021-05-20-03h31m20s/sim.out
│     ├── time: 333038700 | latency: 52.70 | file: simulation-1/483.xalancbmk/instance-11-2D_DRAM_example.config-test-1-2021-05-20-03h31m35s/sim.out
│     ├── time: 338349700 | latency: 52.41 | file: simulation-1/483.xalancbmk/instance-16-2D_DRAM_example.config-test-1-2021-05-20-03h31m37s/sim.out
│     ├── time: 336629100 | latency: 52.89 | file: simulation-1/483.xalancbmk/instance-6-2D_DRAM_example.config-test-1-2021-05-20-03h31m28s/sim.out
│     ├── time: 335075400 | latency: 52.58 | file: simulation-2/483.xalancbmk/instance-1-2D_DRAM_example.config-test-1-2021-09-03-12h08m57s/sim.out
│     ├── time: 333801400 | latency: 51.84 | file: simulation-2/483.xalancbmk/instance-11-2D_DRAM_example.config-test-1-2021-09-03-12h08m49s/sim.out
│     ├── time: 331020400 | latency: 52.96 | file: simulation-2/483.xalancbmk/instance-16-2D_DRAM_example.config-test-1-2021-09-03-12h08m55s/sim.out
│     ├── time: 335626300 | latency: 52.57 | file: simulation-2/483.xalancbmk/instance-21-2D_DRAM_example.config-test-1-2021-09-03-12h08m58s/sim.out
│     └── time: 339716000 | latency: 52.95 | file: simulation-2/483.xalancbmk/instance-6-2D_DRAM_example.config-test-1-2021-09-03-12h08m54s/sim.out
│
├──── TIME
│     ├── list: [336506200, 334672900, 333038700, 338349700, 336629100, 335075400, 333801400, 331020400, 335626300, 339716000]
│     ├── norm: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
│     ├── mean: 335443610.0
│     └── err : 0.0
│
└──── LATENCY
      ├── list: [52.12, 52.56, 52.7, 52.41, 52.89, 52.58, 51.84, 52.96, 52.57, 52.95]
      ├── mean: 52.56
      └── err : 0.42

BENCHMARK: xalancbmk | MEMORY: 3DRAM
│
├──── MEASURES (10)
│     ├── time: 330330900 | latency: 48.68 | file: simulation-1/483.xalancbmk/instance-12-3D_DRAM_example.config-test-1-2021-05-20-03h31m37s/sim.out
│     ├── time: 326177900 | latency: 48.60 | file: simulation-1/483.xalancbmk/instance-17-3D_DRAM_example.config-test-1-2021-05-20-03h31m40s/sim.out
│     ├── time: 324008900 | latency: 47.74 | file: simulation-1/483.xalancbmk/instance-2-3D_DRAM_example.config-test-1-2021-05-20-03h31m23s/sim.out
│     ├── time: 329505400 | latency: 47.08 | file: simulation-1/483.xalancbmk/instance-22-3D_DRAM_example.config-test-1-2021-05-20-03h31m21s/sim.out
│     ├── time: 334041300 | latency: 48.37 | file: simulation-1/483.xalancbmk/instance-7-3D_DRAM_example.config-test-1-2021-05-20-03h31m33s/sim.out
│     ├── time: 325362700 | latency: 47.79 | file: simulation-2/483.xalancbmk/instance-12-3D_DRAM_example.config-test-1-2021-09-03-12h08m53s/sim.out
│     ├── time: 325021800 | latency: 47.83 | file: simulation-2/483.xalancbmk/instance-17-3D_DRAM_example.config-test-1-2021-09-03-12h08m59s/sim.out
│     ├── time: 329468200 | latency: 47.07 | file: simulation-2/483.xalancbmk/instance-2-3D_DRAM_example.config-test-1-2021-09-03-12h09m05s/sim.out
│     ├── time: 325576400 | latency: 47.06 | file: simulation-2/483.xalancbmk/instance-22-3D_DRAM_example.config-test-1-2021-09-03-12h08m54s/sim.out
│     └── time: 328067700 | latency: 49.13 | file: simulation-2/483.xalancbmk/instance-7-3D_DRAM_example.config-test-1-2021-09-03-12h08m59s/sim.out
│
├──── TIME
│     ├── list: [330330900, 326177900, 324008900, 329505400, 334041300, 325362700, 325021800, 329468200, 325576400, 328067700]
│     ├── norm: [0.9816487779422787, 0.9746170066354342, 0.9728866344962313, 0.973860476306023, 0.9923126075553182, 0.9710133898221117, 0.973698133081527, 0.9953108630162975, 0.9700562798564951, 0.9657116532633141]
│     ├── mean: 327756120.0
│     └── err : 0.011284892291451132
│
└──── LATENCY
      ├── list: [48.68, 48.6, 47.74, 47.08, 48.37, 47.79, 47.83, 47.07, 47.06, 49.13]
      ├── mean: 47.94
      └── err : 0.86

BENCHMARK: xalancbmk | MEMORY: PCM
│
├──── MEASURES (10)
│     ├── time: 728169000 | latency: 345.65 | file: simulation-1/483.xalancbmk/instance-13-PCM_MLC_example.config-test-1-2021-05-20-03h31m42s/sim.out
│     ├── time: 755807900 | latency: 342.06 | file: simulation-1/483.xalancbmk/instance-18-PCM_MLC_example.config-test-1-2021-05-20-03h31m38s/sim.out
│     ├── time: 725201600 | latency: 346.44 | file: simulation-1/483.xalancbmk/instance-23-PCM_MLC_example.config-test-1-2021-05-20-03h31m33s/sim.out
│     ├── time: 736015600 | latency: 341.80 | file: simulation-1/483.xalancbmk/instance-3-PCM_MLC_example.config-test-1-2021-05-20-03h31m39s/sim.out
│     ├── time: 741509000 | latency: 343.93 | file: simulation-1/483.xalancbmk/instance-8-PCM_MLC_example.config-test-1-2021-05-20-03h31m40s/sim.out
│     ├── time: 727986000 | latency: 346.13 | file: simulation-2/483.xalancbmk/instance-23-PCM_MLC_example.config-test-1-2021-09-03-12h09m07s/sim.out
│     ├── time: 740352800 | latency: 344.76 | file: simulation-2/483.xalancbmk/instance-13-PCM_MLC_example.config-test-1-2021-09-03-12h09m05s/sim.out
│     ├── time: 765718000 | latency: 337.49 | file: simulation-2/483.xalancbmk/instance-18-PCM_MLC_example.config-test-1-2021-09-03-12h09m00s/sim.out
│     ├── time: 780304400 | latency: 338.27 | file: simulation-2/483.xalancbmk/instance-3-PCM_MLC_example.config-test-1-2021-09-03-12h09m03s/sim.out
│     └── time: 783961200 | latency: 335.13 | file: simulation-2/483.xalancbmk/instance-8-PCM_MLC_example.config-test-1-2021-09-03-12h08m58s/sim.out
│
├──── TIME
│     ├── list: [728169000, 755807900, 725201600, 736015600, 741509000, 727986000, 740352800, 765718000, 780304400, 783961200]
│     ├── norm: [2.1639096099863835, 2.2583480765846295, 2.1775295183412617, 2.1753103372043774, 2.2027477719543556, 2.172603539382479, 2.2179439630870332, 2.3132048659236712, 2.324920305709058, 2.3076958400546337]
│     ├── mean: 748502550.0
│     └── err : 0.07505738451938537
│
└──── LATENCY
      ├── list: [345.65, 342.06, 346.44, 341.8, 343.93, 346.13, 344.76, 337.49, 338.27, 335.13]
      ├── mean: 342.17
      └── err : 4.66

BENCHMARK: xalancbmk | MEMORY: RRAM
│
├──── MEASURES (10)
│     ├── time: 308895800 | latency: 34.90 | file: simulation-1/483.xalancbmk/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h31m27s/sim.out
│     ├── time: 313042400 | latency: 34.44 | file: simulation-1/483.xalancbmk/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h31m31s/sim.out
│     ├── time: 308671500 | latency: 34.89 | file: simulation-1/483.xalancbmk/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h31m25s/sim.out
│     ├── time: 316573100 | latency: 34.32 | file: simulation-1/483.xalancbmk/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h31m29s/sim.out
│     ├── time: 308531200 | latency: 34.90 | file: simulation-1/483.xalancbmk/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-05-20-03h31m34s/sim.out
│     ├── time: 309480600 | latency: 34.44 | file: simulation-2/483.xalancbmk/instance-14-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h08m59s/sim.out
│     ├── time: 310450700 | latency: 34.89 | file: simulation-2/483.xalancbmk/instance-19-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h08m54s/sim.out
│     ├── time: 309894800 | latency: 34.98 | file: simulation-2/483.xalancbmk/instance-24-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h08m55s/sim.out
│     ├── time: 307111400 | latency: 34.87 | file: simulation-2/483.xalancbmk/instance-4-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h09m01s/sim.out
│     └── time: 307672400 | latency: 34.32 | file: simulation-2/483.xalancbmk/instance-9-RRAM_ISSCC_2012_4GB.config-test-1-2021-09-03-12h08m56s/sim.out
│
├──── TIME
│     ├── list: [308895800, 313042400, 308671500, 316573100, 308531200, 309480600, 310450700, 309894800, 307111400, 307672400]
│     ├── norm: [0.9179498030051155, 0.9353682356713077, 0.9268337283324731, 0.9356387784590913, 0.9165315773354116, 0.9236148043097165, 0.9300461292253418, 0.9361803683398364, 0.915039733179432, 0.9056753288040599]
│     ├── mean: 310032390.0
│     └── err : 0.012072103474508267
│
└──── LATENCY
      ├── list: [34.9, 34.44, 34.89, 34.32, 34.9, 34.44, 34.89, 34.98, 34.87, 34.32]
      ├── mean: 34.7
      └── err : 0.33

BENCHMARK: xalancbmk | MEMORY: STTRAM
│
├──── MEASURES (10)
│     ├── time: 319641500 | latency: 43.90 | file: simulation-1/483.xalancbmk/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h31m30s/sim.out
│     ├── time: 319416800 | latency: 44.02 | file: simulation-1/483.xalancbmk/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h31m26s/sim.out
│     ├── time: 324205500 | latency: 44.55 | file: simulation-1/483.xalancbmk/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h31m29s/sim.out
│     ├── time: 325422700 | latency: 45.25 | file: simulation-1/483.xalancbmk/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h31m34s/sim.out
│     ├── time: 332530600 | latency: 43.66 | file: simulation-1/483.xalancbmk/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-05-20-03h31m39s/sim.out
│     ├── time: 323709400 | latency: 44.37 | file: simulation-2/483.xalancbmk/instance-10-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h08m57s/sim.out
│     ├── time: 319474900 | latency: 44.84 | file: simulation-2/483.xalancbmk/instance-15-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h08m53s/sim.out
│     ├── time: 319495100 | latency: 43.56 | file: simulation-2/483.xalancbmk/instance-20-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h09m07s/sim.out
│     ├── time: 325673500 | latency: 44.16 | file: simulation-2/483.xalancbmk/instance-25-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h09m01s/sim.out
│     └── time: 325490700 | latency: 43.92 | file: simulation-2/483.xalancbmk/instance-5-STTRAM_Everspin_4GB.config-test-1-2021-09-03-12h08m57s/sim.out
│
├──── TIME
│     ├── list: [319641500, 319416800, 324205500, 325422700, 332530600, 323709400, 319474900, 319495100, 325673500, 325490700]
│     ├── norm: [0.9498829442072687, 0.9544148928700232, 0.9734769562816573, 0.9617939664199495, 0.9878248790731401, 0.9660792764852328, 0.9570807671867164, 0.965182508389211, 0.9703455897228555, 0.9581259051678461]
│     ├── mean: 323506070.0
│     └── err : 0.012783180792392934
│
└──── LATENCY
      ├── list: [43.9, 44.02, 44.55, 45.25, 43.66, 44.37, 44.84, 43.56, 44.16, 43.92]
      ├── mean: 44.22
      └── err : 0.62
```