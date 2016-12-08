2.7.10や2.7.11は`import _io`あたりで問題が出る

```bash
$ conda create --name py27-djangae python=2.7.9
$ pyenv local anaconda3-4.1.1/envs/py27-djangae
$ pip install -t lib django
$ export PYTHONPATH=`pwd`/lib
```