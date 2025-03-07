Welcome to the LanZouCloud-API wiki!

## How to use?
```
pip install lanzou-api-windfollowingheart
```

```python
from lanzou.api import LanZouCloud
import time
lzy = LanZouCloud()
cookie = {'ylogin': '', 'phpdisk_info': ''}
print(lzy.login_by_cookie(cookie) == LanZouCloud.SUCCESS)
```