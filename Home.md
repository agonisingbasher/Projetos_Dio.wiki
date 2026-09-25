# 📚 Documentação Técnica - Projeto 4

Bem-vindo à documentação oficial dos scripts utilitários do Projeto 4. Abaixo você encontra as especificações técnicas de cada módulo implementado.

## 🔒 Módulo 1: Gerador de Senhas (`gerador_senhas.py`)
Gera senhas criptograficamente seguras combinando letras (maiúsculas e minúsculas), números e caracteres especiais.
* **Dependências:** Bibliotecas nativas `random` e `string`.
* **Uso:** O usuário define o comprimento (inteiro) e a função iterativa constrói a string final.

## 🌡️ Módulo 2: Conversor de Temperatura (`conversor_medidas.py`)
Realiza a conversão de unidades térmicas utilizando a fórmula padrão internacional.
* **Fórmula aplicada:** `(C * 9/5) + 32`
* **Entrada/Saída:** Recebe `float` (Celsius) e retorna `float` (Fahrenheit) formatado com duas casas decimais.

## 🎮 Módulo 3: Jogo de Adivinhação (`jogo_adivinhacao.py`)
Script interativo que demonstra o uso de laços de repetição e controle de estado.
* **Lógica:** Gera um número aleatório entre 1 e 10. O usuário possui 3 tentativas, controladas por um laço `while`.
* **Condicionais:** Utiliza `if/else` e a instrução `break` para interromper o loop em caso de vitória.