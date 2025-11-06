[TOC]
## pytest

### 1. 简介

要求: py3.7+

特点:
* 主要用来接口测试，功能测试也可
* 使用mark标记管理测试用例
* 使用fixture夹具管理前置处理，后置处理
* 支持参数化
* 支持失败重试机制，部分执行，跳过执行，标记失败等
* 支持生成html报告
* 丰富的第三方插件，良好的自定义扩展性
* 兼容其他测试框架，unittest
* 方便和持续集成工具集成CI环境，jenkins

规则:

* 测试文件类: test_*.py 或 *_test.py
* 用例类: class Test*()
* 测试用例: def test*()

案例:

```python

def test_demo():
    print("测试用例")
    assert 100 == 100


class TestDemo:

    # def __init__(self): #     PytestCollectionWarning: cannot collect test class 'TestDemo' because it has a __init__ constructor (from: test_learning.py)
    #     print("__init__: 测试用例类")

    def __call__(self, *args, **kwargs):  # 不同于__init__没有出发warning，导致PytestCollectionWarning,但是没有被调用。可见pytest只会采集测试用例
        print("__call__: 测试用例类")

    def test_demo1(self):
        print("测试用例类")
        x = "this"
        assert "h" in x

    def test_demo2(self):
        x = "this"
        assert hasattr(x, "check")

```

执行:

```shell
pytest test_learning.py -s
```
结果:
```
========================================================================================================= test session starts =========================================================================================================
platform win32 -- Python 3.8.0, pytest-7.1.3, pluggy-1.0.0 -- d:\python38\python.exe
cachedir: .pytest_cache
metadata: {'Python': '3.8.0', 'Platform': 'Windows-10-10.0.22000-SP0', 'Packages': {'pytest': '7.1.3', 'pluggy': '1.0.0'}, 'Plugins': {'anyio': '3.6.1', 'dash': '2.6.1', 'assume': '2.4.3', 'cov': '4.0.0', 'html': '3.2.0', 'metadata'
: '2.0.4', 'rerunfailures': '10.2', 'xdist': '3.0.2'}}
rootdir: D:\py_workspace\2022\learning\02_npytest, configfile: pytest.ini
plugins: anyio-3.6.1, dash-2.6.1, assume-2.4.3, cov-4.0.0, html-3.2.0, metadata-2.0.4, rerunfailures-10.2, xdist-3.0.2
collected 3 items                                                                                                                                                                                                               
test_learning.py::test_demo 测试用例
PASSED
test_learning.py::TestDemo::test_demo1 测试用例类
PASSED
test_learning.py::TestDemo::test_demo2 FAILED

================================================= FAILURES =============================================
_____________________________________________ TestDemo.test_demo2 ______________________________________

self = <test_learning.TestDemo object at 0x0000027F83282D00>

    def test_demo2(self):
        x = "this"
>       assert hasattr(x, "check")
E       AssertionError: assert False
E        +  where False = hasattr('this', 'check')

test_learning.py:22: AssertionError
---------- generated html file: file:///D:/py_workspace/2022/learning/02_npytest/report.html -----------
=================================== short test summary info =============================================
FAILED test_learning.py::TestDemo::test_demo2 - AssertionError: assert False
========================================= 1 failed, 2 passed in 0.12s ===================================

```


常用命令行参数:
- -s 打印测试用例中的输出
- -q 输出简要信息
- -k 这个可以用于跑匹配的测试用例，支持逻辑 and ，not, or
- --lf 重跑上次失败的案例，如果没有失败就重新跑所有的测试用例
- -x 遇到错误就停止
- --markers 查看常用标识
- --fixture 查看夹具
- --reruns=int 测试失败后重新执行的次数
- --reruns-delay=1 重复执行的时间间隔，与reruns配合使用
- --tb=[line|auto|long|short|native|no] 设置失败用例的打印内容
  * line 直接定位到断言所在行
  ```
  ============================================ test session starts =======================================
  platform win32 -- Python 3.8.0, pytest-7.1.3, pluggy-1.0.0
  rootdir: D:\py_workspace\2022\learning\02_npytest, configfile: pytest.ini
  plugins: anyio-3.6.1, dash-2.6.1, assume-2.4.3, cov-4.0.0, html-3.2.0, metadata-2.0.4, rerunfailures-10.2, xdist-3.0.2
  collected 3 items                                                                                             
  test_learning.py::test_demo PASSED                                                            [ 33%]
  test_learning.py::TestDemo::test_demo1 PASSED                                                 [ 66%]
  test_learning.py::TestDemo::test_demo2 FAILED                                                 [100%]

  =============================================== FAILURES ================================================
  D:\py_workspace\2022\learning\02_npytest\test_learning.py:22: AssertionError: assert False
  ---------- generated html file: file:///D:/py_workspace/2022/learning/02_npytest/report.html ------------
  ========================================= short test summary info ========================================
  FAILED test_learning.py::TestDemo::test_demo2 - AssertionError: assert False
  ================================== 1 failed, 2 passed in 0.03s ===========================================
  ```
  * no 不定位错误



### 2. Function函数
#### 2.1 approx
```
approx(expected, rel=None, abs=None, nan_ok: bool = False)
```
* rel 相对误差  |测量值 - 真实值|/真实值
* abs 绝对误差  |测量值-真实值|

默认情况下：采用相对误差且rel=1e-6

作用： 
    
  因为精度问题，表面相等值并不相等，approx()可以判断预期值是否在允许的某个误差内

**注意**： 

rel, abs 计算出的结果都是开区间
```python
from pytest import approx

def approx_t():
    print(1.01 == approx(1, abs=1e-2))

# ==> False  approx(1, abs=1e-2)  == (0.99~1.01)
```

#### 2.2 pytest.fail, pytest.skip, pytest.xfail

作用: 分别将用例置为 失败用例， 跳过用例， 预期失败用例(可以用mark标识替代)


#### 2.3 pytest.importorskip

作用: 导入并返回请求的模块名，如无法导入则跳过当前测试

#### 2.4 pytest.exit

#### 2.5 pytest.main
作用: 主函数执行
```python

if __name__ == "__main__":
    pytest.main(["-vs", "-ra"])
```
#### 2.6 pytest.param


#### 2.7 pytest.raises

#### 2.8 pytest.warns

#### 2.9 pytest.deprecated_call

#### 2.10 pytest.register_assert_rewrite

#### 2.11 pytest.freeze_includes


### 3 配置

特点:
- conftest与运行的用例要在同一个package下，并且有__init__.py
- 无需导入，conftest.py放在根目录就可以全局调用，放在某个package下则在该package下有效
- 所有同目录测试运行前都会执行conftest.py


### 4 夹具 fixture

#### 4.1 作用
* 实现测试前的环境准备，
* 提供测试数据
* 测试后的环境清理工作
* 登录登出操作
* 数据库链接和关闭
* 浏览器打开和关闭

类似于unitest框架里的setup(前置处理)，teardown(后置处理)


#### 4.2 定义夹具
```
@pytest.fixture(fixture_function=None, *, scope='function', params=None, autouse=False, ids=None, name=None)
```
- scope:  作用域参数，4个级别 function, class, module, session，默认function
  * function: 函数级别，默认范围，夹具在测试结束时被销毁
  * class: 类级别，每个类调用一次，夹具在最后一个测试结束时被销毁
  * module: 模块级别，每个模块调用一次，夹具在.py文件中最后一个测试结束时被销毁
  * session: 会话级别，多文件调用一次，夹具在测试会话结束时被销毁。
- params:  一个可选的参数列表，也可以是元组，默认为None。
- ids: 字符串列表，与params配合使用，用于描述测试参数的含义。
- autouse: 默认False，需要显示引用来激活夹具。如果为True，则所有测试函数都可以使用该夹具,**这个慎用**。
- name: 夹具名称 默认取的时夹具的函数名称。

#### 4.3 使用场景
- 场景1： 有的用例需要先链接数据库，最后停止数据库链接
```python
import pytest
import sqlite3
@pytest.fixture(name="connect_db")
def conn_db():
    print("1. 链接数据库")
    conn = sqlite3.connect("gpuinfo.db")
    yield conn
    conn.close()
    print("2. 关闭数据量")

def test_conn_db(connect_db):
    assert connect_db
```
执行结果：
```
test_fixture2.py::test_conn_db 1. 链接数据库
PASSED2. 关闭数据量
```

### 5 Mark标识

**特点:**
- 使用装饰器@pytest.mark.markname标记测试函数，测试类，模块
- 一个mark可以标记多个测试函数， 一个测试函数可以使用多个mark
- 多个mark标记，最接近测试函数的标记将首先迭代
- 运行没有注册的标记，会出现warning警告，解决办法是先注册标记，再使用标记
- 可以在pytest.ini文件中注册自定义标记

**查看标记:**
```shell
pytest --markers
```

#### 5.1 常用标识

##### 5.1.1 skip
```
pytest.mark.skip 无条件跳过测试  `test_mark.py`

pytest.mark.skipif(codition=None, reason=str) 条件为真则跳过测试   `test_mark.py`
```
- 场景：
    * 调试时不行运行这个用例
    * 在某些平台上无法/无需运行这个用例
    * 在某些版本中执行，其他版本跳过
    * 在外部资源不可用时跳过，数据库功能测试时跳过

##### 5.1.2 xfail
```
pytest.mark.xfail(condition=None, *, reason=str, raises=None, strict=False)  `test_mark_xfail.py`
```

- 场景:
    * 某种情况测试结果就应该是失败
    * 功能测试尚未实施或尚未修复的错误，测试时尽可能地预计会失败
    

##### 5.1.3 parametrize
```
pytest.mark.parametrize(argnames, argvalues, indirect=False, ids=None, scope=None, *, _param_mark=None)
```
- 场景:
    * 传参

#### 5.1.4 usefixtures
```
pytest.mark.usefixtures(*names)
```
- 场景: 使用夹具

#### 5.1.5 filterwarnings
- 场景: 处理告警
pytest.mark.filterwarnings(filter) 添加警告过滤器

  |value| description |
  |  ----|----|
  |default|打印发出警告的每个位置(模块+行号)的匹配警告|
  |error| 将匹配的警告变成异常|
  |ignore| 忽略警告|
  |always| 打印警告|
  |module| 每个模块打印第一次出现的匹配警告|
  |once| 仅打印第一次出现的匹配警告|

**使用方法**

i. 使用标签
```python
import warnings
import pytest

def api_v1():
    warnings.warn(UserWarning("api v1, should use function from v2"))
    return 1

def test_one():
    assert api_v1() == 1

@pytest.mark.filterwarnings("ignore:api v1")
def test_two():
    assert api_v1() == 1

@pytest.mark.filterwarnings("error:api v1")
def test_three():
    assert api_v1() == 1

@pytest.mark.filterwarnings("default: api v1")
def test_four():
    assert api_v1() == 1

@pytest.mark.filterwarnings("always: api v1")
def test_five():
    assert api_v1() == 1

@pytest.mark.filterwarnings("module: api v1")
def test_six():
    assert api_v1() == 1

@pytest.mark.filterwarnings("module: api v1")
def test_seven():
    assert api_v1() == 1
```

ii. 使用配置文件
```ini
[pytest]
filterwarnings =
  error:: SyntaxWarning
  ignore::UserWarning
```

####  5.2自定义标签

- pytest.ini中注册自定义标签:

```ini
[pytest]
markers=
    markname: description

```

- 使用钩子函数注册自定义标签
```python
def pytst_configure(config):
    config.addinivalue_line(
        "markers", "env(name): mark test to run only on name enviroment"
    )

```

### 6 钩子函数

**功能分类**

- 引导钩子
    * pytest_load_initial_conftest(early_config, parser, args): 在命令行选项解析之前实现初始conftest文件的加载
    * pytest_cmdline_parse(pluginmanagerm, args): 返回一个初始化的配置对象，解析指定的args
    * pytest_cmdline_main(config): 要求执行主命令行动作，默认实现将调用configure hooks 和 runtest_mainloop
- 初始化钩子
- 用例收集钩子
- 用例执行钩子
- 报告钩子
- 调试钩子

















### 执行部分案例
- 方法一： 使用自定义标签
    在测试方法上添加自定义标签
```python
import pytest
@pytest.mark.ios
def test_ios_xxx():
    pass

def test_android_xxx():
    pass

if __name__ == "__main__":
     pytest.main(["-s", "test_xxx.py", "-m=ios"])
```
  如果不想执行ios，可以-m "not ios"

- 方法二： 使用文件名::类名::方法名指定需要执行的测试
```shell
pytest test_mark_xxx.py::test_ios_xxx
```

- 方法三: 使用参数 -k 组合调用执行部分用例
```shell
pytest -k "TestClass and test_one"
```
支持逻辑运算符 and、or、not

## 参数化与数据驱动框架实现
### 1. fixture参数化
fixture 通过固定参数request传递
```python
# conftest.py
import pytest
data = [
    {"url": "https://www.baidu.com", "http": "get"},
    {"url": "https://www.google.com", "http": "post"}
    ]

@pytest.fixture(scope="function", params=data)
def f_function(request):
    print(f"fixture部分-url:{request.param['url']}")
    print(f"fixture部分-http:{request.param['http']}")
    return request.param

```
```python
# test_request.py
def test_args(f_function):
    print("测试用例-url：{}".format(f_function['url']))
    print("测试用例-http：{}".format(f_function['http']))
```

结果:
```
test_request.py::test_args[f_function0] fixture部分-url:https://www.baidu.com
fixture部分-http:get
测试用例-url：https://www.baidu.com
测试用例-http：get
PASSED
test_request.py::test_args[f_function1] fixture部分-url:https://www.google.com
fixture部分-http:post
测试用例-url：https://www.google.com
测试用例-http：post
PASSED
```
分析：
- fixture参数化涉及到 参数params (列表，元组皆可)， 内置的request 
- params的长度 决定执行测试用例的次数
- 然而可见 `test_args[f_function0]`, `test_args[f_function1]`并无法区分参数的区别，因此需要使用ids参数。

**ids 为每一组参数打上标识**
```python
# conftest.py
import pytest
data = [
    {"url": "https://www.baidu.com", "http": "get"},
    {"url": "https://www.google.com", "http": "post"}
    ]

ids = ["get_baidu", "post_google"]

@pytest.fixture(scope="function", params=data, ids=ids)
def f_function(request):
    print(f"fixture部分-url:{request.param['url']}")
    print(f"fixture部分-http:{request.param['http']}")
    return request.param
```
```python
# test_request.py
def test_args(f_function):
    print("测试用例-url：{}".format(f_function['url']))
    print("测试用例-http：{}".format(f_function['http']))
```
结果:
```
test_request.py::test_args[get_baidu] fixture部分-url:https://www.baidu.com
fixture部分-http:get
测试用例-url：https://www.baidu.com
测试用例-http：get
PASSED
test_request.py::test_args[post_google] fixture部分-url:https://www.google.com
fixture部分-http:post
测试用例-url：https://www.google.com
测试用例-http：post
PASSED
```

分析：
`test_args[get_baidu]` `test_args[post_google]`可以看到参数作用。

### 2. fixture传两个参数与数据驱动结合
- 场景: 数据是从list等格式传入，或从文件读来的， 传递多个参数并进行组合测试。
```python
import pytest

test_user_data1 = [{'user': 'linda', 'password': '888888'},
                   {'user': 'servenruby', 'password': '123456'},
                   {'user': 'test01', 'password': ''}]
test_user_data2 = [{'q': '中国平安', 'count': 3, 'page': 1},
                   {'q': '阿里巴巴', 'count': 2, 'page': 2},
                   {'q': 'pdd', 'count': 3, 'page': 1}]

@pytest.fixture(scope='module')
def login_r(request):
    user = request.param['user']
    pwd = request.param['password']
    print('\n用户名:%s,密码:%s' % (user, pwd))


@pytest.fixture(scope='module')
def query_param(request):
    q = request.param['q']
    count = request.param['count']
    page = request.param['page']
    print('查询的搜索词%s' % q)
    return request.param


# 这是pytest的数据驱动,indeirect=True是把login_r,query_param当作函数去执行
# 从下往上执行
# 两个数据进行组合测试，有3*3个测试用例执行(test_user_data1的个数*test_user_data2的个数
@pytest.mark.parametrize('query_param', test_user_data2, indirect=True)
@pytest.mark.parametrize('login_r', test_user_data1, indirect=True)
def test_login(login_r, query_param):
    # 登陆用例
    print(login_r)
    print(query_param)
```
分析：

- pytest.mark.parametrize(indirect=True) indirect=True 将夹具函数当作函数执行
- 多个mark装饰函数时，从下往上执行

### 第三方插件

#### 1. 生成报告

安装依赖:
```
pip install pytest-html
```

使用方法:
- 命令行使用
```
pytest --html=report.html
```
- 配置文件使用
``` ini
# pytest.ini

[pytest]
addopts = --html=report.html 

```
注意:

可添加 --self-contained-html 将样式合并到单个html中

定制化测试报告:



#### 2.多线程并行与分布式执行
安装依赖:

```shell
pip install pytest-xdist 
```
前提: 用例之间相互独立，没有执行顺序，可随机执行，可重复运行不影响其他用例

使用方法:
```
pytest -n 3 
```
`3` 代表分3个并发。当测试时间较短时，采用并发方式可能反而导致测试时间变长


