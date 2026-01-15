# how to add a new role on SAM
For this, you need to go under the hood.
1. first, change the Role view model:
    - open the file `app/interface/view_models/user.py`
    - add your new role here: 

```python
class RoleEnum(str, Enum):
    admin = "admin"
    user = "user"
    manager = "manager",
    your_new_role = "your_new_role"
```

2. secondly, you need to add your new role on db in __uppercase__, one way or another
   you should probaly update the _seed db script_ in `scripts/03_seed_bd.sql`