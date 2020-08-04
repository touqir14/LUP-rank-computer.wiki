# Experimental Setup
Since there are cases where LUP-rank-computer has been seen to fail, it is worth comparing it to an approximate rank computational algorithm such as the rankQB_pb from the [paper](https://arxiv.org/pdf/1503.07157.pdf) (See figure 4). The rankQB_pb algorithm has three parameters : ``` eps, P, b ```, where ```eps``` is a tolerance parameter, ```P``` is usually set to 1 or 2 for enhanced accuracy and ```b``` is a block parameter that trades off accuracy with speed. Choosing a larger ```b``` value results in faster execution and lower accuracy. In the experiments shown below, for each configuration, ```n x n``` rank deficient matrices ```A``` are generated 100 times using the following code where k is the target rank. Each time, k is chosen randomly such that ```0 < k <= n```.
```python
x = numpy.random.rand(n, k)
A = x @ x.T
```
For each configuration, the success rate of an algorithm is defined as the % of times when that algorithm reports the correct rank. For a given ```n x n``` dimensional matrix, 4 configurations have been set such that ```b``` is varied within ```{1,2,5,10}```. Once a ```b``` value is set for a configuration, the result with the best accuracy is chosen by repeating the experiments for ```eps : {1e-7, 1e-8, 1e-9, 1e-10, 1e-11, 1e-12, 1e-13, 1e-14}``` . ```P``` is set to 2. Below, Speedup is defined as <img src="https://render.githubusercontent.com/render/math?math=\dfrac{\text{Average runtime of rankQB_pb}}{\text{Average runtime of LUP-rank-computer}}">

### 100 by 100 case

| b | speedup | rankQB_pb accuracy | LUP-rank-computer accuracy|
|---|---------|--------------------|---------------------------|
| 1 |0.915    |   100%             |      100%                 |
| 2 |2.103    |	   43%			   |      100%                 |
| 5 |0.301    |    19%             |      100%                 |
| 10|0.083    |     7%             |      100%                 |


### 1000 by 1000 case


| b | speedup | rankQB_pb accuracy | LUP-rank-computer accuracy|
|---|---------|--------------------|---------------------------|
| 1 | 79.244  |   100%             |       98%                 |
| 2 | 43.672  |	   58%			   |       98%                 |
| 5 | 29.162  |    14%             |       98%                 |
| 10| 8.183   |    14%             |       98%                 |

