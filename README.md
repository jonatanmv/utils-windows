# Utils for windows

## Buttons for Hibernate and Shutdown

- Shutdown
```
%windir%\System32\shutdown.exe /s /f /t 0
```

- Hibernate
```
%windir%\System32\shutdown.exe /h
```

## rsync folders

```
# Para simular añadir opcioon "/L"
robocopy "C:\Music\FLAC" "E:\FLAC" /MIR /Z /R:2 /W:5 /FFT
```
