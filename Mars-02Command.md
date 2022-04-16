Mars command

## 命令如下 

###  通过一个jsonString 来执行命令
```
Document executeCommand(String jsonCommand); 
```

### 通过 原生的MongoDB Document 执行命令
```
Document executeCommand(Document command); 
```

### 通过 原生的MongoDB Document 及ReadPreference来执行命令
```
Document executeCommand(Document command, ReadPreference readPreference); 
``` 
