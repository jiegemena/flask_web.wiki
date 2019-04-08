#flask


## 一、 启动项目


### 1、启动

> app.py   

```
from flask import Flask
app = Flask(__name__)


@app.route('/')
def hello_world():
    return 'Hello World!'


if __name__ == '__main__':
    app.run()
```

> requirements.txt

```
flask
```


## 二、 配置

> 添加文件 config.py

- 配置一定要大写

```
DEBUG = True
PORT = 8080
```

> 修改 app.py

```
from flask import Flask
app = Flask(__name__)


@app.route('/', methods=['GET', 'POST'])
def hello_world():
    return 'Hello World!'

# get /login
@app.route('/login')
def login():
    return 'login'

# get /home/test
@app.route('/home/<action>')
def home(action):
    return 'home:' + action


if __name__ == '__main__':
    app.config.from_object('config')
    app.run(port=app.config["PORT"])
```

## 三、蓝图

```
admin.py

from flask import Blueprint

admin_bp = Blueprint('admin', __name__, template_folder="templates", static_url_path='', static_folder='static')


@admin_bp.route('/')
def index():
    # blog_bp.config['log'].info('enter admin')
    return 'admin'




app.py

app.register_blueprint(admin_bp, url_prefix='/admin')

```

## 四、使用蓝图后获取 app.config

导入 current_app 包就可以了

```
from flask import current_app


current_app.config['HOST']

```

## 五、 拦截器
1、 Blueprint 一样可以使用，用法一样

```
    @app.after_request
    def after_request(response):
        token = 'test'
        response.set_cookie('csrf_token', token)
        print('request end')
        return response

    @app.before_request
    def print_request_info():
        print("请求地址：" + str(request.path))
        print("请求方法：" + str(request.method))
        print("---请求headers--start--")
        print(str(request.headers).rstrip())
        print("---请求headers--end----")
        print("GET参数：" + str(request.args))
        print("POST参数：" + str(request.form))

```