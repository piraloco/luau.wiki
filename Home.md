```lua
type Dict<K,V> = {[K]: V}
type Object<K,V,P> = Dict<K,V> & P

type Person<Name,Age> = Object<
  {"name"} | {"age"},
  {Name} | {Age}, {
    name: {Name},
    age: {Age},
  }
>

local carl: Person<"Carl","20"> = {
  name = {"Carl"},
  age = {"20"},
}


local keys = keyOf(carl)
--     ^? `{"name"} | {"age"}`

local values = valueOf(carl)
--      ^? `{"Carl"} | {"20"}`

local name = carl.name
--     ^? `{"Carl"}`

local age = carl.age
--     ^? `{"20"}`


```