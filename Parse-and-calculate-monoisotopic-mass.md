```
from mass2chem.formula import *

mass = {
    'C': 12,
    'H': 1.007825,
    'Fe': 55.934938,
    'N': 14.003074,
    'O': 15.994915,
}

def cal_mass(D):
    _m = 0
    for k,v in D.items():
        _m += v * mass[k]
    return _m

>>> parse_chemformula_dict('C20H12')
{'C': 20, 'H': 12}

>>> cal_mass(parse_chemformula_dict('C34H32FeN4O4'))
616.177294

>>> cal_mass(parse_chemformula_dict('C20H12'))
252.0939
```