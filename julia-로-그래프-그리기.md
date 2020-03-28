## 3.2.7 ReLU 함수

```julia
function relu(x)
    if x > 0
        return x
    else
        return 0
    end
end
```

그래프 그리기

```julia
using Plots
x = range(-5.0, 5.0, step = 0.1)
y = relu.(x)
plot(x,y)
```

![relu 그래프](https://github.com/LOPES-HUFS/DeepLearning_for_Julia/blob/master/images/relu.png?raw=true)