# Killer-Key  :3

<p align="center">
  
  <img width="300" height="250" alt="imagem" src="https://github.com/user-attachments/assets/b419d69c-ebe4-4230-b98c-36dd83aa626f" />

</p>

---

**Killer-Key** é um projeto de estudo em C que captura eventos de teclado diretamente do **X Server** (Ambiente gráfico Linux) e envia o texto digitado de forma automatizada para um canal do Discord através de um **Webhook**.

> ⚠️ **Aviso Importante:** Este projeto foi desenvolvido estritamente para fins educacionais e de estudo sobre as bibliotecas `X11` e `libcurl`. O uso desta ferramenta para monitorar dispositivos sem autorização explícita é ilegal.

---

## 🚀 Funcionalidades

* **Captura de Teclado (Keylogging):** Monitora o estado das teclas do sistema usando a biblioteca X11.
* **Filtro de Texto:** Ignora comandos complexos e foca na formação de palavras e frases (espaços e caracteres simples).
* **Envio Automatizado:** Envia as mensagens acumuladas para o Discord assim que a tecla `Enter` (`Return`) é pressionada ou quando o limite de 100 caracteres é atingido.
* **Interface Minimalista:** Exibe a logo em arte ASCII personalizada no terminal durante a execução.

---

## 🛠️ Pré-requisitos

Antes de compilar, você precisa instalar as ferramentas de compilação e as bibliotecas de desenvolvimento do **X11** e do **cURL** no seu sistema Linux.

No **Ubuntu/Debian**, instale usando:
```bash
sudo apt update
sudo apt install build-essential libx11-dev libcurl4-openssl-dev
```


### ⚙️ Configuração

Antes de compilar, você precisa definir para onde os dados capturados serão enviados:

    Abra o arquivo main.c.

    Localize a linha correspondente ao Webhook:


   #define WEBHOOK_URL "YOU WEBHOOK"

    Substitua "YOU WEBHOOK" pela URL do Webhook gerada nas configurações do seu servidor do Discord.

# 📦 Compilação e Execução

Para compilar o Killer-Key, utilize o gcc vinculando as bibliotecas -lX11 e -lcurl:
Bash

```
gcc main.c -o m -lX11 -lcurl
```

Para rodar o programa executável gerado:
```
Bash

./m
```
