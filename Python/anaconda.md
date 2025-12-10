# anaconda 解决python的环境管理工具
|命令                                 |功能|
|:------------------------------------|:-------------------------------------|
|conda env list				|列举所有环境及保存路径|
|conda create -n `<name>` python=3.xx		|创建一个名为`<name>`的环境，python版本为3.xx|
|conda remove -n `<name>` --all		|删除名为`<name>`的环境|
|conda activate `<name>`		|激活(进入)名为`<name>`的环境|
|conda deactivate			|退出当前环境|
|python --version			|查看当前环境的Python版本|
|pip list			|列举当前环境安装的所有包|
|pip install `<package>`==x.xx		|为当前环境安装名为`<package>`的包，包的版本为x.xx|
|pip show `<package>`			|查看当前环境中`<package>`这个包的信息|
|pip uninstall `<package>`		|为当前环境卸载名为`<package>`的包|