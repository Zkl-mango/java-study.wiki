压测接口：/spu/goods/slow/10000023827800  
由于服务器配置较低，本次压测线程数分别为200，300，400  

# GC类型
## 默认类型
### 启动参数：
![image](https://github.com/Zkl-mango/java-study/assets/46810783/9f4a2cb9-1281-4145-8d8c-23cd6501be48)
### RT:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/64b7ac0b-30e7-4ca3-b668-ec9462126172)
### TPS:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/64bc00a0-57a5-48b9-b2ed-11b676106ed5)
### GC 的统计信息、堆内存统计信息、吞吐量:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/c1b3e0b5-0fbd-4592-abea-03abcd26c73a)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/9a7ff81d-7ce0-46d0-bcdc-3a53dbcb1ba2)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/044f128e-1d3a-4199-9c74-3dd54f737e24)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/10b8ea39-0271-48ef-9f74-3994fc6a07de)

## 吞吐量优先组合
### 启动参数：
![image](https://github.com/Zkl-mango/java-study/assets/46810783/c7a2c3d4-f97d-47f0-a61f-98fe8ad4f2f5)
### RT:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/037e7a0f-f6c3-4354-a509-b1525c868ab6)
### TPS:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/45fbb781-25d8-40e2-b69b-d7456d3cf040)
### GC 的统计信息、堆内存统计信息、吞吐量:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/14de7c39-52d3-46bb-a4cb-16ca333f02c9)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/cf46be5a-a6b4-413a-a991-f56f12848883)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/68b28bae-7fd0-4fed-a642-b54bba4e7245)

## 响应时间优先组合
### 启动参数：
![image](https://github.com/Zkl-mango/java-study/assets/46810783/e595ee11-01b0-4319-8e96-fd942b82556b)
### RT:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/5b2f0d5e-38d5-4d2c-9b61-e9e25139ca64)
### TPS:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/8c1436ed-7d4c-4775-bdf0-651d91021fdf)
### GC 的统计信息、堆内存统计信息、吞吐量:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/e5e558a2-5591-4337-814d-f7eaac81178d)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/5da8f561-a72a-41cc-8f8d-b79f2327f406)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/0ff1fa1f-792e-4508-8a84-cc048dde81b7)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/e5444c5a-15b2-4385-a19e-f0034f8082db)

## 全功能垃圾收集器G1组合
### 启动参数：
![image](https://github.com/Zkl-mango/java-study/assets/46810783/e1e7675f-3c1f-419a-939c-a4651acc5cd1)
### RT:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/9de4bbd2-f298-4fee-8fd1-a7b58ac74695)
### TPS:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/c0dd1303-39b2-4cad-b7c2-83102ade9bad)
### GC 的统计信息、堆内存统计信息、吞吐量:
![image](https://github.com/Zkl-mango/java-study/assets/46810783/3f8e9c6a-c8aa-48d5-a40c-ee3eab007d55)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/e3789ef2-5f6a-424f-9266-5869911fa792)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/02a8564c-95d4-4b76-97bc-c4e8b6df309c)
![image](https://github.com/Zkl-mango/java-study/assets/46810783/c259df9a-710b-4dd1-a767-91c8c074bac4)
