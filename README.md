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
# Para simular añadir opcion "/L"
robocopy "C:\CDs" E:\ /MIR /R:2 /W:5 /FFT /XD "System Volume Information" "$RECYCLE.BIN"
```
