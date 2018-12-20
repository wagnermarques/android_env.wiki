#Algumas anotações sobre como utilizar o android sdk via linha de comando


# Listar targets (imagens)
O comando "android" está depreciado, mas pra quem usa cordova vale a pena manter ele funcionando porque o cordova faz uso dele. 

android list target

Esse comando é o mesmo que

# Problemas comuns

O comando sdkmanager --update pode revelar o seguinte problema:
Warning: File C:\Users\Aluno\.android\repositories.cfg could not be loaded.
Não parece ser um problema de verdade porque tudo funciona sem ele, por isso acabei nao resolvendo. 
Um possibilidade seria criar um arquivo em branco mas é melhor deixar assim, pelo menos por enquanto até compreender melhor isso.




# Referencias
https://stuff.mit.edu/afs/sipb/project/android/docs/tools/devices/managing-avds-cmdline.html
