---
title: Normalize number string
tags: [python, string, numbers]
---

Convert a number stored as a string (with commas) into a float.

```python
def normalize_number_string(value):
    value = value.strip()
    if "," in value:
        value = value.replace(",", "")
    return float(value)


normalize_number_string("1,234.56")  # 1234.56
normalize_number_string(" 10,000 ")  # 10000.0
