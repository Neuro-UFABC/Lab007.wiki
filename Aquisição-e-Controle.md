# Inventário
- Dispositivo de aquisição A/D USB National Instrumente [NI USB-6363](https://www.ni.com/docs/en-US/bundle/pcie-pxie-usb-63xx-features/resource/370784k.pdf)
- Bloco de conectores para placa de aquisição National Instrumentes [NI SCB-68A](https://www.ni.com/pt-br/support/documentation/supplemental/17/scb-68-and-scb-68a---daq-multifunction-i-o-accessory-guide.html)
- Placa de aquisição A/D National Instruments [NI PCI-6143](https://www.ni.com/docs/en-US/bundle/ni-611x-612x-613x-6143-features/resource/370781h.pdf) (2x)
- Placa de aquisição A/D National Instruments [NI PCI-6120](https://www.ni.com/docs/en-US/bundle/ni-611x-612x-613x-6143-features/resource/370781h.pdf) 
- Bloco de conectores BNC para placas National Instruments [BNC-2110](https://www.ni.com/docs/en-US/bundle/bnc-2110-getting-started/resource/372121f.pdf) (2x)
- Bloco de conectores BNC para placas National Instruments [BNC-2120](https://www.ni.com/docs/en-US/bundle/bnc-2120-getting-started/resource/372123d.pdf) com encoder de quadratura, sensores de temperatura, gerador de funções
- Controladores PID 
    - West [6400](https://www.west-cs.com/assets/Manuals/59228-4-N6400-Concise-manual-EN.pdf)
    - West [6100+](https://www.west-cs.com.br/wp-content/uploads/2019/03/Manual-Controladores-West-S%C3%A9rie-P-Plus_rev2016_1.pdf)
- Fluxômetros de massa (2x)
- Controlador e Servomotor [WEG SCA-05](https://versatronicsul.com.br/wp-content/uploads/2019/02/WEG-SCA-05.pdf)
- Válvulas solenóide (?)
- Motores de passo (?)
- Câmera de alta velocidade [Photron Fastcam X1280 PCI](https://www.manualslib.com/manual/831125/Photron-Fastcam-X-1280pci.html#manual)
# Receitas

## Aquisição com placas NI
No momento, temos um computador (Hodgkin - na mesa da janela da direita) com uma placa NI-PCI6143 instalada. Não é necessário instalar driver ou executar programa algum para usá-la. Sugiro fazer todo tipo de aquisição usando as [bindings para Python](https://nidaqmx-python.readthedocs.io/en/latest/) do driver nativo da National (chamado [NIDAQ-mx](https://www.ni.com/docs/en-US/bundle/ni-daqmx/page/daqhelp/daqhelp.html)). Veja o snippet abaixo, que lê alguns dados do canal analógico 0 e mostra num gráfico:
```python
import nidaqmx
import matplotlib.pylab as plt

with nidaqmx.Task() as task:
    task.ai_channels.add_ai_voltage_chan("Dev1/ai0") # canal de entrada analógica 0
    task.timing.cfg_samp_clk_timing(100_000,  # adquire a 100 Khz
            sample_mode=nidaqmx.constants.AcquisitionType.CONTINUOUS)
    x = task.read(number_of_samples_per_channel=1000) # toma 1000 samples

f, ax = plt.subplots()
ax.plot(x)
plt.show()

```

