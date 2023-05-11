# Inventário
(Quantidade enorme de componentes a classificar)

### Componentes through hole
- Família resistores 5%
- Família resistores 1%
- Capacitores poliéster, eletrolíticos, cerâmicos
- Diodos diversos
- Ponte retificadora
- Transistores diversos

### Circuitos integrados
- Família lógica TTL 7400
- Família lógica CMOS 4000 
- Série LM
- Amplificadores operacionais (tipo 741/324)

### Microcontroladores
- Arduino duemilanove, uno (x2)
- TI launchpad

### Motores de passo
- Driver TB6600 (para motores maiores, até 5A)
- Driver A4988
- Driver TMC2208
- Breakout para A4988 e TMC2208 (para facilitar conexões)

### Ferramentas
- Estação solda Weller
- Osciloscópio digital (2x)
    - Tektronix [TDS3032](https://download.tek.com/manual/071038201web_6.pdf)
- Osciloscópio analógico (2x)
    -  Instrutherm [OA230](https://www.instrutherm.com.br/media/hexaattachment/products/attachments/o/a/oa-230_1.pdf)
- Gerador de funções [Tektronix AFG320](https://w140.com/tekwiki/wiki/AFG320)
- Fonte de bancada (3x)
    - Instrutherm [FA3050](https://www.instrutherm.com.br/media/hexaattachment/products/attachments/f/a/fa-3050_vers_pdf.pdf)
- Ponte LCR (capacímetro / indutímetro / ohmimetro de precisão) [Instrutherm RLC850](https://www.instrutherm.com.br/media/catalog/product/r/l/rlc-850_vers_pdf.pdf)



# Receitas

## Motores de passo
Para controlar [motores de passo](https://cdn-learn.adafruit.com/downloads/pdf/all-about-stepper-motors.pdf), precisamos de 
- Motor de passo - é importante saber quantos fases têm, o que dá pra descobrir pelo numero de fios).
- Driver: circuito que gera a corrente necessária para alimentar o motor. Nós temos alguns para motores de duas fases bipolares (4 fios).
- Microcontrolador: em teoria, dá pra controlar o driver diretamente usando botões para dar cada passo (o driver precisa de um pulso em um pino de entrada para avançar um passo). Na vida real, costumamos usar um microcontrolador para gerenciar isso (é mais fácil escrever um loop do que apertar um botão 100 vezes). 

Para o uso dos nossos drivers com um Arduino, veja o [exemplo](../blob/master/eletronica/motor-passo/motor_passo/motor-passo.ino). 