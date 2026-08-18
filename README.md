1º passo: Abrir o Docker

2º passo: Executar no terminal(tela preta) do windows/powershell

"docker pull mysql:8.0"

3º passo: Baixa uma imagem do bd mysql 8.0

"docker run  --name qualquernome -e MYSQL_ROOT_PASSWORD=qualquersenha -p 3306:3306 -d mysql:8.0"