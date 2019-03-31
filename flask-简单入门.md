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


@app.route('/')
def hello_world():
    return 'Hello World!'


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
