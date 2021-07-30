## 'Error message in bash'

***

## 1. simple command (환경변수 관련 x)
### 1. 명령어가 잘못된 경우
```
bash-3.2$ lo
bash: lo: command not found

bash-3.2$ echi
bash: echi: command not found
```
> **shell name: command: command not found**

### 2. 명령어는 맞는데 argument가 잘못인 경우
```
bash-3.2$ cd asv
bash: cd: asv: No such file or directory
```
> **shell name: command: argument: No such file or directory**

### 3. redirection 위치가 없는 경우

```
bash-3.2$ hi <
bash: syntax error near unexpected token `newline'

bash-3.2$ hi >
bash: syntax error near unexpected token `newline'

bash-3.2$ hi >>
bash: syntax error near unexpected token `newline'

bash-3.2$ hi <<
bash: syntax error near unexpected token `newline'
```
-> **shell name: syntax error near unexpected token 'newline'** ; 

***
## 2. env (환경변수)
### 1-1. 명령어는 맞는데 argument가 잘못인 경우 (env)
```
bash-3.2$ env inyang
env: inyang: No such file or directory
```
> **env: argument: No such file or directory**

### 1-2. 명령어는 맞는데 argument가 잘못인 경우 (export)
```
bash-3.2$ export -
bash: export: `-': not a valid identifier
```
> **shell name: export: 'argument': not a valid identifier**

```
