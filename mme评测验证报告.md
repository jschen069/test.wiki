### aisbench运行配置
```
from ais_bench.benchmark.models import VLLMCustomAPIChat
from ais_bench.benchmark.utils.postprocess.model_postprocessors import extract_non_reasoning_content

models = [
    dict(
        attr="service",
        type=VLLMCustomAPIChat,
        abbr="vllm-api-general-chat",
        path="/home/weights/Qwen3.5-35B-A3B",
        model="qwen3.5",
        stream=False,
        request_rate=0,
        use_timestamp=False,
        retry=2,
        api_key="",
        host_ip="localhost",
        host_port=8005,
        url="",
        max_out_len=16384,
        batch_size=16,
        trust_remote_code=False,
        generation_kwargs=dict(
            temperature=0,
            ignore_eos=False,
            enable_thinking=False,
        ),
        pred_postprocessor=dict(type=extract_non_reasoning_content),
    )
]

```
### aisbench运行结果

```
root@ascend910c-05:/workspace/benchmark# ais_bench --models vllm_api_general_chat --datasets mme_gen_base64 --num-prompts 10
[W929 03:02:17.914829410 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
[2026-09-29 03:02:23,995] [ais_bench] [INFO] Loading vllm_api_general_chat: /workspace/benchmark/ais_bench/benchmark/configs/./models/vllm_api/vllm_api_general_chat.py
[2026-09-29 03:02:24,001] [ais_bench] [INFO] Loading mme_gen_base64: /workspace/benchmark/ais_bench/benchmark/configs/./datasets/mme/mme_gen_base64.py
[2026-09-29 03:02:24,003] [ais_bench] [INFO] Loading example: /workspace/benchmark/ais_bench/benchmark/configs/./summarizers/example.py
[2026-09-29 03:02:24,038] [ais_bench] [INFO] Current exp folder: outputs/default/20260929_030211
[2026-09-29 03:02:24,038] [ais_bench] [INFO] Keeping the first 10 prompts for dataset [mme]
[2026-09-29 03:02:24,139] [ais_bench] [INFO] Starting inference tasks...
[2026-09-29 03:02:24,144] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-29 03:02:24,172] [ais_bench] [INFO] Launch TasksMonitor, PID: 23017, Refresh interval: 0.5, Run in background: False
[2026-09-29 03:02:24,172] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+---------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------+
| Task Name                 |   Process | Progress                                          | Time Cost   | Status   | Log Path                                 | Extend Parameters                                 |
+===========================+===========+===================================================+=============+==========+==========================================+===================================================+
| vllm-api-general-chat/mme |     23021 | [##############################] 10/10 [0.1 it/s] | 0:13:38     | finish   | logs/infer/vllm-api-general-chat/mme.out | {'POST': 10, 'RECV': 10, 'FINISH': 10, 'FAIL': 0} |
+---------------------------+-----------+---------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------+
[2026-09-29 03:16:21,215] [ais_bench] [INFO] Inference tasks completed.
[2026-09-29 03:16:21,230] [ais_bench] [INFO] Starting evaluation tasks...
[2026-09-29 03:16:21,237] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-29 03:16:21,311] [ais_bench] [INFO] Launch TasksMonitor, PID: 23610, Refresh interval: 0.5, Run in background: False
[2026-09-29 03:16:21,311] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
| Task Name                 |   Process | Progress   | Time Cost   | Status   | Log Path                                | Extend Parameters   |
+===========================+===========+============+=============+==========+=========================================+=====================+
| vllm-api-general-chat/mme |     23614 | NA         | 0:00:09     | finish   | logs/eval/vllm-api-general-chat/mme.out | None                |
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
[2026-09-29 03:16:45,637] [ais_bench] [INFO] Evaluation tasks completed.
[2026-09-29 03:16:45,642] [ais_bench] [INFO] Summarizing evaluation results...
dataset    version    metric         mode      vllm-api-general-chat
---------  ---------  -------------  ------  -----------------------
mme        e21f0f     artwork/ACC    gen                       70.00
mme        e21f0f     artwork/ACC+   gen                       60.00
mme        e21f0f     artwork/score  gen                      130.00
mme        e21f0f     ACC            gen                       70.00
mme        e21f0f     ACC+           gen                       60.00
mme        e21f0f     Perception     gen                      130.00
mme        e21f0f     Cognition      gen                        0.00
mme        e21f0f     MME Score      gen                      130.00
[2026-09-29 03:16:45,648] [ais_bench] [INFO] write summary to /workspace/benchmark/outputs/default/20260929_030211/summary/summary_20260929_030211.txt
[2026-09-29 03:16:45,648] [ais_bench] [INFO] write csv to /workspace/benchmark/outputs/default/20260929_030211/summary/summary_20260929_030211.csv


The markdown format results is as below:

| dataset | version | metric | mode | vllm-api-general-chat |
|----- | ----- | ----- | ----- | -----|
| mme | e21f0f | artwork/ACC | gen | 70.00 |
| mme | e21f0f | artwork/ACC+ | gen | 60.00 |
| mme | e21f0f | artwork/score | gen | 130.00 |
| mme | e21f0f | ACC | gen | 70.00 |
| mme | e21f0f | ACC+ | gen | 60.00 |
| mme | e21f0f | Perception | gen | 130.00 |
| mme | e21f0f | Cognition | gen | 0.00 |
| mme | e21f0f | MME Score | gen | 130.00 |

[2026-09-29 03:16:45,648] [ais_bench] [INFO] write markdown summary to /workspace/benchmark/outputs/default/20260929_030211/summary/summary_20260929_030211.md
```

官方评测脚本：
```
root@ascend910c-05:/workspace/benchmark# python calculation.py --results_dir outputs/default/20260929_030211/results/vllm-api-general-chat/mme_results
=========== Perception ===========
total score: 130.0 

         artwork  score: 130.0


```


### 全量aisbench
```
root@ascend910c-05:/workspace/benchmark# ais_bench --models vllm_api_general_chat --datasets mme_gen_base64                 
[W929 03:36:02.667795270 FunctionLoader.cpp:48] Warning: LD_PRELOAD detected, FunctionLoader prefers RTLD_DEFAULT for symbol resolution. (function operator())
[2026-09-29 03:36:11,318] [ais_bench] [INFO] Loading vllm_api_general_chat: /workspace/benchmark/ais_bench/benchmark/configs/./models/vllm_api/vllm_api_general_chat.py
[2026-09-29 03:36:11,327] [ais_bench] [INFO] Loading mme_gen_base64: /workspace/benchmark/ais_bench/benchmark/configs/./datasets/mme/mme_gen_base64.py
[2026-09-29 03:36:11,331] [ais_bench] [INFO] Loading example: /workspace/benchmark/ais_bench/benchmark/configs/./summarizers/example.py
[2026-09-29 03:36:11,387] [ais_bench] [INFO] Current exp folder: outputs/default/20260929_033553
[2026-09-29 03:36:11,546] [ais_bench] [INFO] Starting inference tasks...
[2026-09-29 03:36:11,555] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-29 03:36:11,618] [ais_bench] [INFO] Launch TasksMonitor, PID: 28703, Refresh interval: 0.5, Run in background: False
[2026-09-29 03:36:11,619] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+-------------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------------+
| Task Name                 |   Process | Progress                                              | Time Cost   | Status   | Log Path                                 | Extend Parameters                                       |
+===========================+===========+=======================================================+=============+==========+==========================================+=========================================================+
| vllm-api-general-chat/mme |     28707 | [##############################] 2374/2374 [0.1 it/s] | 2:45:53     | finish   | logs/infer/vllm-api-general-chat/mme.out | {'POST': 2374, 'RECV': 2374, 'FINISH': 2374, 'FAIL': 0} |
+---------------------------+-----------+-------------------------------------------------------+-------------+----------+------------------------------------------+---------------------------------------------------------+
[2026-09-29 06:22:34,855] [ais_bench] [INFO] Inference tasks completed.
[2026-09-29 06:22:34,917] [ais_bench] [INFO] Starting evaluation tasks...
[2026-09-29 06:22:34,947] [ais_bench] [INFO] Partitioned into 1 tasks.
[2026-09-29 06:22:35,083] [ais_bench] [INFO] Launch TasksMonitor, PID: 43652, Refresh interval: 0.5, Run in background: False
[2026-09-29 06:22:35,084] [ais_bench] [INFO] Start launch task state board ...
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
| Task Name                 |   Process | Progress   | Time Cost   | Status   | Log Path                                | Extend Parameters   |
+===========================+===========+============+=============+==========+=========================================+=====================+
| vllm-api-general-chat/mme |     43656 | NA         | 0:00:22     | finish   | logs/eval/vllm-api-general-chat/mme.out | None                |
+---------------------------+-----------+------------+-------------+----------+-----------------------------------------+---------------------+
[2026-09-29 06:24:09,726] [ais_bench] [INFO] Evaluation tasks completed.
[2026-09-29 06:24:09,756] [ais_bench] [INFO] Summarizing evaluation results...
dataset    version    metric                       mode      vllm-api-general-chat
---------  ---------  ---------------------------  ------  -----------------------
mme        e21f0f     artwork/ACC                  gen                       64.25
mme        e21f0f     artwork/ACC+                 gen                       45.50
mme        e21f0f     artwork/score                gen                      109.75
mme        e21f0f     celebrity/ACC                gen                       81.76
mme        e21f0f     celebrity/ACC+               gen                       70.59
mme        e21f0f     celebrity/score              gen                      152.35
mme        e21f0f     code_reasoning/ACC           gen                       97.50
mme        e21f0f     code_reasoning/ACC+          gen                       95.00
mme        e21f0f     code_reasoning/score         gen                      192.50
mme        e21f0f     color/ACC                    gen                       95.00
mme        e21f0f     color/ACC+                   gen                       90.00
mme        e21f0f     color/score                  gen                      185.00
mme        e21f0f     commonsense_reasoning/ACC    gen                       90.00
mme        e21f0f     commonsense_reasoning/ACC+   gen                       84.29
mme        e21f0f     commonsense_reasoning/score  gen                      174.29
mme        e21f0f     count/ACC                    gen                       91.67
mme        e21f0f     count/ACC+                   gen                       86.67
mme        e21f0f     count/score                  gen                      178.33
mme        e21f0f     existence/ACC                gen                      100.00
mme        e21f0f     existence/ACC+               gen                      100.00
mme        e21f0f     existence/score              gen                      200.00
mme        e21f0f     landmark/ACC                 gen                       78.00
mme        e21f0f     landmark/ACC+                gen                       62.00
mme        e21f0f     landmark/score               gen                      140.00
mme        e21f0f     numerical_calculation/ACC    gen                      100.00
mme        e21f0f     numerical_calculation/ACC+   gen                      100.00
mme        e21f0f     numerical_calculation/score  gen                      200.00
mme        e21f0f     OCR/ACC                      gen                       92.50
mme        e21f0f     OCR/ACC+                     gen                       85.00
mme        e21f0f     OCR/score                    gen                      177.50
mme        e21f0f     position/ACC                 gen                       95.00
mme        e21f0f     position/ACC+                gen                       90.00
mme        e21f0f     position/score               gen                      185.00
mme        e21f0f     posters/ACC                  gen                       89.46
mme        e21f0f     posters/ACC+                 gen                       83.67
mme        e21f0f     posters/score                gen                      173.13
mme        e21f0f     scene/ACC                    gen                       81.25
mme        e21f0f     scene/ACC+                   gen                       65.00
mme        e21f0f     scene/score                  gen                      146.25
mme        e21f0f     text_translation/ACC         gen                       95.00
mme        e21f0f     text_translation/ACC+        gen                       90.00
mme        e21f0f     text_translation/score       gen                      185.00
mme        e21f0f     ACC                          gen                       81.89
mme        e21f0f     ACC+                         gen                       70.01
mme        e21f0f     Perception                   gen                     1647.32
mme        e21f0f     Cognition                    gen                      751.79
mme        e21f0f     MME Score                    gen                     2399.10
[2026-09-29 06:24:09,817] [ais_bench] [INFO] write summary to /workspace/benchmark/outputs/default/20260929_033553/summary/summary_20260929_033553.txt
[2026-09-29 06:24:09,818] [ais_bench] [INFO] write csv to /workspace/benchmark/outputs/default/20260929_033553/summary/summary_20260929_033553.csv


The markdown format results is as below:

| dataset | version | metric | mode | vllm-api-general-chat |
|----- | ----- | ----- | ----- | -----|
| mme | e21f0f | artwork/ACC | gen | 64.25 |
| mme | e21f0f | artwork/ACC+ | gen | 45.50 |
| mme | e21f0f | artwork/score | gen | 109.75 |
| mme | e21f0f | celebrity/ACC | gen | 81.76 |
| mme | e21f0f | celebrity/ACC+ | gen | 70.59 |
| mme | e21f0f | celebrity/score | gen | 152.35 |
| mme | e21f0f | code_reasoning/ACC | gen | 97.50 |
| mme | e21f0f | code_reasoning/ACC+ | gen | 95.00 |
| mme | e21f0f | code_reasoning/score | gen | 192.50 |
| mme | e21f0f | color/ACC | gen | 95.00 |
| mme | e21f0f | color/ACC+ | gen | 90.00 |
| mme | e21f0f | color/score | gen | 185.00 |
| mme | e21f0f | commonsense_reasoning/ACC | gen | 90.00 |
| mme | e21f0f | commonsense_reasoning/ACC+ | gen | 84.29 |
| mme | e21f0f | commonsense_reasoning/score | gen | 174.29 |
| mme | e21f0f | count/ACC | gen | 91.67 |
| mme | e21f0f | count/ACC+ | gen | 86.67 |
| mme | e21f0f | count/score | gen | 178.33 |
| mme | e21f0f | existence/ACC | gen | 100.00 |
| mme | e21f0f | existence/ACC+ | gen | 100.00 |
| mme | e21f0f | existence/score | gen | 200.00 |
| mme | e21f0f | landmark/ACC | gen | 78.00 |
| mme | e21f0f | landmark/ACC+ | gen | 62.00 |
| mme | e21f0f | landmark/score | gen | 140.00 |
| mme | e21f0f | numerical_calculation/ACC | gen | 100.00 |
| mme | e21f0f | numerical_calculation/ACC+ | gen | 100.00 |
| mme | e21f0f | numerical_calculation/score | gen | 200.00 |
| mme | e21f0f | OCR/ACC | gen | 92.50 |
| mme | e21f0f | OCR/ACC+ | gen | 85.00 |
| mme | e21f0f | OCR/score | gen | 177.50 |
| mme | e21f0f | position/ACC | gen | 95.00 |
| mme | e21f0f | position/ACC+ | gen | 90.00 |
| mme | e21f0f | position/score | gen | 185.00 |
| mme | e21f0f | posters/ACC | gen | 89.46 |
| mme | e21f0f | posters/ACC+ | gen | 83.67 |
| mme | e21f0f | posters/score | gen | 173.13 |
| mme | e21f0f | scene/ACC | gen | 81.25 |
| mme | e21f0f | scene/ACC+ | gen | 65.00 |
| mme | e21f0f | scene/score | gen | 146.25 |
| mme | e21f0f | text_translation/ACC | gen | 95.00 |
| mme | e21f0f | text_translation/ACC+ | gen | 90.00 |
| mme | e21f0f | text_translation/score | gen | 185.00 |
| mme | e21f0f | ACC | gen | 81.89 |
| mme | e21f0f | ACC+ | gen | 70.01 |
| mme | e21f0f | Perception | gen | 1647.32 |
| mme | e21f0f | Cognition | gen | 751.79 |
| mme | e21f0f | MME Score | gen | 2399.10 |

[2026-09-29 06:24:09,819] [ais_bench] [INFO] write markdown summary to /workspace/benchmark/outputs/default/20260929_033553/summary/summary_20260929_033553.md
```

### 官方评测脚本
```
root@ascend910c-05:/workspace/benchmark# python calculation.py --results_dir outputs/default/20260929_033553/results/vllm-api-general-chat/mme_results
=========== Perception ===========
total score: 1647.3155262104842 

         existence  score: 200.0
         count  score: 178.33333333333331
         position  score: 185.0
         color  score: 185.0
         posters  score: 173.12925170068027
         celebrity  score: 152.3529411764706
         scene  score: 146.25
         landmark  score: 140.0
         artwork  score: 109.75
         OCR  score: 177.5


=========== Cognition ===========
total score: 751.7857142857142 

         commonsense_reasoning  score: 174.28571428571428
         numerical_calculation  score: 200.0
         text_translation  score: 185.0
         code_reasoning  score: 192.5
```
