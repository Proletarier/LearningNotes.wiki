java取范围内的随机值
---
```
  return random.nextInt(max) % (max - min + 1) + min;  
```