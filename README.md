# Marlin-GTMax3D-A2v2


Baseado no incrível trabalho de [**@mirandadan**](https://github.com/mirandadam) de [configuração de impressoras **GTMax3D** para o firmware **Klipper**](https://github.com/mirandadam/klipper_gtmax3d), resolvi tentar algo similar para atualizar o [**Marlin**](https://github.com/MarlinFirmware/Marlin), firmware original de minha **A2v2**, de um modo que não necessite de adições ou alterações no hardware

*Não tenho qualquer relação comercial, patrocínio, vínculo, etc. com a empresa GTMax3D, exceto pelo fato de ter comprado uma impressora Core A2V2 usada em 2025. A empresa não divulga código fonte do firmware nem documentação específica para fazer esse tipo de alteração. Se você não quer perder a garantia, faz uso profissional da sua impressora ou não pode arriscar que ela fique sem condições de operação por algum tempo, não tente estas modificações*

O suporte da **GTMax3D** me forneceu o binário (formato **.hex**) do firmware original da **A2v2** (**Marlin Legacy**), me dando mais segurança para testar configurações novas, e sempre me respondeu rapidamente para esta e outras consultas. Gostaria também de agradecer a [**@oliof**](https://github.com/oliof), [**@dbuezas**](https://github.com/dbuezas), [**@narno2202**](https://github.com/narno2202), [**@ellensp**](https://github.com/ellensp) e [**@thinkyhead**](https://github.com/thinkyhead), contribuidores do projeto **Marlin**, pela ajuda com a configuração e até resolução de bugs relacionados a recursos mais novos

## Compilação e instalação

Abra pasta da configuração que estiver instalando e substitua os arquivos equivalentes no código-fonte do Marlin. Depois simplesmente siga as [instruções de compilação](https://github.com/MarlinFirmware/Marlin?tab=readme-ov-file#building-marlin-21) do projeto

## Opção 2.1.2.X (Standard Motion)

Essa configuração faz uso do planejador de trajetório padrão do Marlin, o único disponível até a versão **2.1.2.X**. Ela permite utilizar recursos não disponíveis no firmware original da GTMax3D, como [**ZV Input Shaping**](https://marlinfw.org/docs/gcode/M593.html), [**Linear Advance**](https://marlinfw.org/docs/gcode/M900.html) e [rotina de limpeza de bico](https://marlinfw.org/docs/gcode/G012.html), mas notei que o input shaping torna a tela de usuário muito pouco responsiva e o linear advance provoca movimentos muitos bruscos no extrusor (existe uma opção de suavização, mas só funciona em placas 32-bits), ao ponto de eu mesmo preferir deixar o valor do **M900** em Zero

## Opção 2.1.2.X-TMC2208

Igual à opção **2.1.2.X** em tudo exceto na configuração dos motores, aqui preparada para os drivers silenciosos **TMC2208** vendidos em um kit de atualização pela própria GTMax3D. Caso o movimento dos motores esteja invertido, inverta as posições dos conectores dos cabos dos motores afetados

## Opção 2.1.3.X (Fixed-Time Motion)

Essa configuração faz uso do [novo sistema de planejamento de trajetória (**FTM**)](https://marlinfw.org/docs/gcode/M494.html) adicionado ao Marlin a partir da versão **2.1.3.X**, que também muda a forma como o input shaping e o linear advance são processados. Foi preciso reduzir bastante alguns parâmetros para que o Arduino Mega conseguisse rodar, mas na minha experiência consigo bons resultados, o linear advance não causa tanto barulho (é bem mais viável usar valores pequenos) e a tela responde melhor

## Opção 2.1.3.X-TMC2208

Equivalente à opção **2.1.2.X-TMC2208** mas para a versão mais nova do firmware, com **FTM** habilitado

## Opção 2.1.3.X-ReARM

Caso decida fazer upgrade para uma placa de controle 32-bits, esta opção já tem os parâmetros mais adequados para uma [**Re-ARM RAMPS**](https://www.kickstarter.com/projects/1245051645/re-arm-for-ramps-simple-32-bit-upgrade) que substitui o Arduino Mega Original. Esse modelo é difícil de ser encontrado hoje mas é possível adaptar facilmente para uma [**BigTreeTech SKR 1.4**](https://global.bttwiki.com/SKR%20V1.4.html), baseada no mesmo processador, modificando a diretiva **MOTHERBOARD** em **Configuration.h**

## Melhorias no equipamento

Além das [dicas de redução de ruído](https://www.kickstarter.com/projects/1245051645/re-arm-for-ramps-simple-32-bit-upgrade) do **@mirandadan**, recomendo utilizar um tubo **Capricorn** para o extrusor bowden, além de aplicar o [Kevlar hack](https://www.printables.com/model/1110589-kevlar-bowden-sheath-system-instant-print-quality) para reduzir a deformação do caminho feito pelo filamento, e com isso melhorar o desempenho do linear advance
