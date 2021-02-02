1. Создать виртуальную машину с Win 8.1 в VirtualBox
2. При помощи VBoxManager конвертировать vdi образ машины в img (vdi -> img)
   ~\VBoxManage clonehd disk.vdi disk.img --format raw
   (путь должен быть без пробелов)
3. при помощи утилиты dd.exe записать .img образ на Сfast Card (bs=100k or 1000k)
