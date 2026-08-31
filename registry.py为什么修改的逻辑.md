 改动前,registry.py 里每个 Registry 的构造都同时做了两件事(以 MODELS 为例,registry.py:69):

  MODELS = Registry('model', locations=get_locations('models'))
  #                                    └─ 此刻(等号右边还没算完,MODELS 尚未赋值)就急切 import 插件子包

  改动的核心就是把「登记位置」和「导入插件」拆成两个时刻:

  1. 构造期只登记,不导入(get_locations,registry.py:22)——现在只返回核心位置字符串 ais_bench.benchmark.models,没有任何 import 副作用,17 个 Registry 一行一行干净地构造完;
  2. 探测逻辑原样保留但拆出来(get_plugin_locations,registry.py:33)——还是原来的 entry point 探测 + __import__ + 异常跳过,只是不再在构造期调用;
  3. 文件末尾统一延迟探测(registry.py:102)——全部 Registry 构造完成后,循环把每个插件子包探测一遍,把探测到的位置追加到对应 Registry 的 _locations。

  为什么能解决

  关键在于插件模块被 import 的时刻,MODELS 等全局变量是否已经赋值。

  改动前的时序:

  registry.py 执行中
    L69: MODELS = Registry('model', locations=get_locations('models'))
                   └─ RHS 求值中急切导入插件 models 包
                       └─ vllm_prefix_cache_api.py: from ...registry import MODELS
                           └─ MODELS 还没赋值完成!→ 循环导入失败
                               └─ 被 except ImportError 吞掉,插件位置被静默丢弃

  更糟的是失败不是"无痕"的:失败链在 sys.modules 里留下残留——api_models 已载入、models 被清理。之后 run 执行 prefix_cache_perf.py 再导入插件时,vllm_custom_api.py 的函数体会在 models/__init__.py
  从未运行过的情况下执行,其第 8 行才第一次触发 models/__init__,而 __init__ 第 3 行又回头 import 半初始化的 vllm_custom_api → 你看到的 cannot import name 'VLLMCustomAPI'。

  改动后的时序:

  registry.py 执行中
    L69: MODELS = Registry('model', locations=['ais_bench.benchmark.models'])  # 只登记,零副作用
    ...其余 16 个 Registry 依次构造完,MODELS/LOAD_DATASET/ICL_* 全部赋值...
    L102: MODELS._locations += get_plugin_locations('models')
                            └─ 此刻才导入插件 models 包
                                └─ vllm_prefix_cache_api.py: from ...registry import MODELS
                                    └─ MODELS 已赋值 ✓ → 注册 VLLMPrefixCacheAPI 成功

  探测导入整个链路干净完成(vllm_custom_api → models/__init__ 首次执行 → 其内部 L1/L2 先绑定 BaseAPIModel/LMTemplateParser → L3 顺利导入 → 全部完成),没有失败、没有残留、位置真实注册进 Registry。之后 run
  执行配置时,这些模块都已完整加载,直接从 sys.modules 缓存命中,不再有二次导入的机会——无论什么导入顺序都安全。

  另外这其实是在向框架自身的设计对齐:mmengine 的 Registry 本来就是懒导入 locations(首次 get() 时才 import_module,有 _imported 标志)。ais_bench
  自己的核心模块位置从不急切导入,唯独插件包被急切探测——这个不对称的急切导入就是 bug 源。修复后插件和核心模块走同一套"登记位置、按需导入"的语义。