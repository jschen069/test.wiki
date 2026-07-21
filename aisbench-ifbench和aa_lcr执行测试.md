* 首先下载conda wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
* 安装conda
* 创建docker
* 下载benchmark
* 下载modelscope 
* modelscope 下载ifbench和aa_lcr
*进入docker下载依赖
* pip安装依赖
pip3 install -e ./ --use-pep517 -i https://mirrors.aliyun.com/pypi/simple/
pip3 install -r requirements/api.txt -i https://mirrors.aliyun.com/pypi/simple/
pip3 install -r requirements/extra.txt -i https://mirrors.aliyun.com/pypi/simple/
pip install setuptools==69.5.1 -i https://mirrors.aliyun.com/pypi/simple/
pip install emoji -i https://mirrors.aliyun.com/pypi/simple/
pip install syllapy -i https://mirrors.aliyun.com/pypi/simple/
* 下载https://github.com/nltk/nltk_data/archive/refs/heads/gh-pages.zip。拷贝至，bench的同一级目录下。因为nltk.data.find(f'tokenizers/{data_name}')，是会在 nltk 配置的所有搜索路径下拼接tokenizers/punkt_tab，优先从 ~/nltk_data 开始
~/nltk_data/tokenizers/punkt_tab   ← 第一个被搜索
~/miniconda3/envs/evalscope/nltk_data/tokenizers/punkt_tab
/usr/share/nltk_data/tokenizers/punkt_tab
* 调配置，然后执行aisbench执行测试
