1. Instalar o MicroPython no kit:
<br>a. Baixar MicroPython para ESP32:
https://micropython.org/download/esp32
<br>b. Gravar a partir deste site: 
https://github.com/adafruit/Adafruit_WebSerial_ESPTool na porta 0x1000

2. Para criar blocos, verificar pino do sensor/atuador
https://github.com/pion-labs/pion-educational-kits/wiki/Hardware-CanSat

3. Fazer o FORK do BIPES no github (https://github.com/BIPES/BIPES/)
(de forma a poder trabalhar no fork)

4. Gerar o bloco desejado usando a ferramenta block-factory
https://blockly-demo.appspot.com/static/demos/blockfactory/index.html

Selecionar definition: JavaScript e gerador Python

https://www.dropbox.com/s/m4doz0psj26k3hc/blocks.png

![](https://uc6bcad7a7858c8f842046f5170c.previews.dropboxusercontent.com/p/thumb/ABSRsdYeo1akkZuRCsEPOd2kRdXeGzBpM4_8TtgfS-guldeLq0SmLOdB1YqEQyGw7yhIcfmza0l6FKZ0kztOwLyN9g-Ht_cDGKTHgT6i4PxnRkL-1YrNDEqDAse0qmbeRF1l3GP4wzWADXJTdWNHqSrlFPFKVCe5-t2YYCmQE1uNk8kvFZFPucmXAqYTq4_kqLvPOqQVevyPoDH5WurrJjsfuOJz-cXxmcSK8ZSH3gxbr-pdZUPvp6hmgu2Meb2XT9LhdlV5k4Q7VI_UhkpZVkkRdBWKtSPjVrR-WtLFjPwn054Dta836HEstKXxZ4bwa0JP6eo04KOJWwstRM3z33VBDBaOeDCRQ-NWNFkthRr2YZnt2tpBCLhd4ECIlusXUICQyXx5JUk0qDhEIQBN5fNA/p.png?fv_content=true&size_mode=5)

)

Após criar o bloco no block-factory, copiar o trecho gerado acima e colar nos arquivos do passo 4 - em seu fork

4. Para criar blocos no BIPES, editar 3 arquivos:

arquivos na pasta ui/core:

generator_stubs.js

Blockly.Python['pion_cansat_beep'] = function(block) {
  var value_duracao = Blockly.Python.valueToCode(block, 'duracao', Blockly.Python.ORDER_ATOMIC);

Blockly.Python.definitions_['import_pwm'] = 'from machine import PWM';
Blockly.Python.definitions_['import_pin'] = 'from machine import Pin';

  var code = "pwm25 = PWM(Pin(25))\npwm25.freq(1500)\npwm25.duty(100)\nimport time\ntime.sleep(" + value_duracao + ")\npwm25.deinit()";
        
  return code;
};


----


block_definitions.js

Blockly.Blocks['pion_cansat_beep'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("Buzzer");
    this.appendValueInput("duracao")
        .setCheck(null)
        .appendField("Dura<C3><A7><C3><A3>o (segundos)");
    this.setPreviousStatement(true, null);
    this.setNextStatement(true, null);
    this.setColour(230);
 this.setTooltip("aciona o buzzer por X segundos");
 this.setHelpUrl("");
  }
};



----

na pasta toolbox, editar o esp32.xml:

  <category name="PION Buzzer">
    <block type="pion_cansat_beep">
    </block>
  </category>


(sobre placa, inserir o bloco desejado no toolbox desejado, por exemplo: toolbox_esp32.xml)


5. carregar e testar 
acessar o arquivo ui/index.html no navegador web, a partir da pasta instalada

(no modo offline, rodar "make offline" na pasta onde o BIPES foi baixado




Outras Informações úteis

LEDs ligados no expansor
MCP23017 - expansor

Pinagem
Sensor de CO2: CCS811B-JOPD500
Barômetro: BMP280
Acelerômetro, Gyro e Magnetômetro: MPU-9250
Temperatura: SHT20