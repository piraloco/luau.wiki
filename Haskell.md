# List

```haskell
data [a] = a:[a] | []

map :: (a -> b) -> [a] -> [b]
map f [] = []
map f a:as = (f a):(map f as)
```