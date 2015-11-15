Welcome to the wildfly9 wiki!


Para criação da imagem docker é simples.

1. Crie um diretorio local.
mkdir ../exemplo
2. Crie o arquivo com nome Dockerfile.
vi Dockerfile ou nano Dockerfile , o editor de sua preferência.

3. Utilize o conteúdo do Dockerfile do repositório e salve no arquivo criado.
[Dockerfile-Wildfly]

4. Construa a imagem:
docker build -t usuariohub/nomedorepositorio:versão .

