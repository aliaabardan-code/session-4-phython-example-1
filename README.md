# session-4-phython-example-1
session 4 phython example 1
#student grades
grades=[75,90,55,82,40,95,68]
print("grades is :", grades)
sum_grades=sum(grades)
print("sum of grades equal:",sum_grades)
average_grades=sum_grades/len(grades)
print("average of grades equal:",average_grades)
print("max grades,",max(grades))
print("min grades:",min(grades))
i=0
sum2=0
for i in grades:
    if i >=50:
        sum2+=1
print("student number have grades above 55:",sum2)
