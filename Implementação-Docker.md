# **Objetivo**

Utilizar Docker para executar os testes automatizados do projeto em um ambiente isolado e reproduzível.

## **Dockerfile Utilizado**
FROM python:3.11

WORKDIR /app

COPY . .

CMD ["python", "-m", "unittest", "teste_busca.py"]

## **Comandos Executados**
docker run hello-world

docker build --no-cache -t busca-estrutura .

docker run --rm busca-estrutura

## **Resultado Obtido**
..
----------------------------------------------------------------------
Ran 2 tests in 0.000s

OK