# Marlin-GTMax3D-A2v2


Baseado no incrível trabalho de [**@mirandadan**](https://github.com/mirandadam) de [configuração de impressoras **GTMax3D** para o firmware **Klipper**](https://github.com/mirandadam/klipper_gtmax3d), resolvi tentar algo similar para atualizar o [**Marlin**](https://github.com/MarlinFirmware/Marlin), firmware original de minha **A2v2**, de um modo que não necessite de adições ou alterações no hardware.

*Não tenho qualquer relação comercial, patrocínio, vínculo, etc. com a empresa GTMax3D, exceto pelo fato de ter comprado uma impressora Core A2V2 usada em 2025. A empresa não divulga código fonte do firmware nem documentação específica para fazer esse tipo de alteração. Se você não quer perder a garantia, faz uso profissional da sua impressora ou não pode arriscar que ela fique sem condições de operação por algum tempo, não tente estas modificações.*

O suporte da GTMax3D me forneceu o binário do firmware original da A2v2 (Marlin Legacy), me dando mais segurança para testar configurações novas, e sempre me respondeu rapidamente para esta e outras consultas. Gostaria também de agradecer a [**@oliof**](https://github.com/oliof), [**@dbuezas**](https://github.com/dbuezas), [**@narno2202**](https://github.com/narno2202), [**@ellensp**](https://github.com/ellensp) e [**@thinkyhead**](https://github.com/thinkyhead), contribuidores do Marlin, pela ajuda com a configuração e até resolução de bugs relacionados a recursos mais novos.

## Compilação e instalação

Abra pasta da versão que estiver instalando e substitua os arquivos equivalentes no código-fonte do Marlin. Depois simplesmente siga as [instruções de compilação](https://github.com/MarlinFirmware/Marlin?tab=readme-ov-file#building-marlin-21) do projeto

## Versão Standard Motion (2.1.2.X)

Essa configuração faz uso do planejador de trajetório padrão do Marlin, o único disponível até a versão **2.1.2.X**. Ela permite utilizar recursos não disponíveis no firmware original da GTMax3D, como [**ZV Input Shaping**](https://marlinfw.org/docs/gcode/M593.html), [**Linear Advance**](https://marlinfw.org/docs/gcode/M900.html) e [rotina de limpeza de bico](https://marlinfw.org/docs/gcode/G012.html), mas notei que o input shaping torna a tela de usuário muito pouco responsiva e o linear advance provoca movimentos muitos bruscos no extrusor (existe uma opção de suavização, mas só funciona em placas 32-bits)

## Versão Fixed-Time Motion (2.1.3.X)

Essa configuração faz uso do novo sistema de planejamento de trajetória adicionado ao Marlin a partir da versão **2.1.3.X**, que também muda a forma como o input shaping e o linear advance são processados. Foi preciso reduzir bastante alguns parâmetros para que o Arduino Mega conseguisse rodar, mas na minha experiência consigo bons resultados, o linear advance não causa tanto barulho e a tela responde melhor

