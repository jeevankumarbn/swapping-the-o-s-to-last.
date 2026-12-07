n = [2,0,8,0,9]
n.sort()
print(n)

for i in range(3):
    last = n.pop()
    print(last)

    n.insert(0, last)
print(n)
