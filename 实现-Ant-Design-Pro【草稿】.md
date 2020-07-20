**这是草稿**

***

Ant Design Pro 首页：https://preview.pro.ant.design/dashboard/analysis

## 可能的实现

### 时间选择器 起止日期

一个参数

![](https://raw.githubusercontent.com/touch-callable/touch-callable/master/wiki/images/time_range_selector.png)

```

def test(time_range: ):
  pass

test((start_datetime, end_datetime))

一个 tuple 就可以了。

# 自定义一个类型

用户代码里怎么调用

from datetime import datetime
from typing import NamedTuple

class DatetimeRange(NamedTuple):
    start: datetime = detetime.now()
    end: datetime

def test(time_range: DatetimeRange):
  print(time_range.start, time_range.end)
```

### 同一个表格有多个按钮

一样的函数签名不同的函数名，再通过配置的方式实现。


## 布局

用简单的表格？
