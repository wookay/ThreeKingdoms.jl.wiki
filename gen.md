```
f = open("人名錄.jl", "w")
f2 = open("인명록.jl", "w")
write(f, "# generated\n")
write(f2, "# generated\n")
write(f, "module 人名錄 # ThreeKingdoms\n")
write(f2, "module 인명록 # ThreeKingdoms\n")
for line in readlines("list.txt")
    isempty(line) && continue
    _,b = split(line, "\">")
    c,_ = split(b, "</a")
    k,h = split(replace(c, ")"=>""), "(")
    k = strip(k)
    write(f, string("const ", h, " = ", (名=h, 한글=k,), "\n"))
    write(f2, string("const ", k, " = ", (名=h, 한글=k,), "\n"))
    @info :line (k,h)
end
write(f, "end # module ThreeKingdoms.人名錄\n")
write(f2, "end # module ThreeKingdoms.인명록\n")
close(f)
close(f2)
```