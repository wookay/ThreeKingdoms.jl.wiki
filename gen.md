- Ref: http://sgj.kr/

```julia
f = open("人名錄.jl", "w")
write(f, "# generated\n")
write(f, "module 人名錄 # ThreeKingdoms\n")
登場人物 = Vector()
for line in readlines("list.txt")
    isempty(line) && continue
    _,b = split(line, "\">")
    c,_ = split(b, "</a")
    k,h = split(replace(c, ")"=>""), "(")
    k = strip(k)
    write(f, string("const ", h, " = ", (名=h, 이름=k,), "\n"))
    push!(登場人物, h)
    @info :line (k,h)
end
write(f, "\n")
write(f, string("""登場人物 = Dict(""", join(map(x -> string("\"$x\"", " => ", x), 登場人物), ", "), ")"))
write(f, "end # module ThreeKingdoms.人名錄\n")
close(f)
```