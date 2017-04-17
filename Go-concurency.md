# Go Concurrency
the languages we are using are still the ones created when we had single core CPUs, such as Java or C++. They lack a proper concurrency support by design.
## Concurrency VS. Parallelism
- Concurrency is about dealing with many things at once
- Parallelism is about doing many things at the same time

![tandem bike](http://www.2011.handmadebicycleshow.com/wp-content/uploads/2011/01/Tetra-Tandem-Coupled-Complete.jpg "tandem bike")

![figure 1](http://i67.tinypic.com/1416s5v.jpg "figure 1")

Recap:
concurrency is about structure and parallelism is about execution

## Goroutine
- demo1: [Hello world!](https://play.golang.org/p/crY9hIbvuA)
- demo2: [Wait Group](https://play.golang.org/p/m2i7C_H_mX) 
- demo3: [wait group + callback](https://play.golang.org/p/q529A19tQ3)
- demo4: [mutex](https://play.golang.org/p/1gNR_CZ2Ka)
- demo5: [Channels](https://play.golang.org/p/CFcQuU9sC_)
- demo6: [concurrent singleton using chanel](https://play.golang.org/p/CRM-Hwz-vW)
- demo6: [concurrent singleton using RWMutex](https://play.golang.org/p/IAGsK1r1SZ)

## Barrier pattern
- demo [Barrier](https://play.golang.org/p/x19ePJhjkM)

## Pipeline pattern
![figure 2](http://i66.tinypic.com/2q221yo.jpg "")
![figure 3](http://i64.tinypic.com/21j0p4p.jpg "")
- demo [Pipeline](https://play.golang.org/p/hCAWpPOO-8)

## Workers pool pattern
- demo [Workers pool pattern](https://play.golang.org/p/ZseWvB5xxR)