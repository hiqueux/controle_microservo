# Controle de Microservo com Potenciômetro

Discente: Henrique Marques Tonioti

Docente: Amanda Paul Dull

Esse repositório serve de exemplo para a entrega de atividades da matéria de IoT.

[![Simular no Tinkercad](https://img.shields.io/badge/Simular%20no-Tinkercad-orange?style=for-the-badge&logo=autodesk)](https://www.tinkercad.com/things/gl5rMYr2EaW-circuito-2?sharecode=72zQrPHtRcJH6fbsl4R60hB215l_W_izhQ6NBY3NNcU)

## Enunciado

Nesta atividade foi realizada a integração de um potenciômetro e um microservo utilizando um Arduino UNO.

O potenciômetro funciona como dispositivo de entrada, permitindo controlar a posição do microservo de acordo com a leitura realizada pelo Arduino.

## Funcionamento

O Arduino realiza a leitura do potenciômetro através da entrada analógica A0.

O valor obtido, que varia de 0 a 1023, é convertido para uma faixa de 0 a 180 graus. Esse valor é então enviado ao microservo conectado ao pino digital 9.

Dessa forma, ao girar o potenciômetro, a posição do microservo é alterada proporcionalmente.

## Componentes utilizados

| Quantidade | Componente |
|---|---|
| 1 | Arduino UNO |
| 1 | Protoboard |
| 1 | Potenciômetro |
| 1 | Microservo |
| 1 | Cabo USB |
| - | Fios jumper |
