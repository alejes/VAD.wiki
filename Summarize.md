Необходимые характеристики для идеального детектора активности голоса это: 
* надежность
* устойчивость
* точность
* адаптивность
* простота
* возможность применения в реальном времени
* без информации о присутствующем шуме
Достичь устойчивости к шуму сложнее всего. В условиях высокого [SNR (Signal-to-noise ratio)](http://gruzdoff.ru/wiki/%D0%9E%D1%82%D0%BD%D0%BE%D1%88%D0%B5%D0%BD%D0%B8%D0%B5_%D1%81%D0%B8%D0%B3%D0%BD%D0%B0%D0%BB/%D1%88%D1%83%D0%BC), простейшие VAD алгоритмы работают удовлетворительно, но при условиях низкого SNR все алгоритмы VAD деградируют до определенной степени. В тоже время, алгоритм VAD должен оставаться простым, для удовлетворения требования применимости в реальном времени. 

**Поэтому простота и устойчивость к шуму** — это две существенные характеристики практичного детектора активности речи.


Среди всех характеристик, Short-term Energy и zero-crossing rate из-за своей простоты использовались чаще. Однако, они сильно деградируют при наличии шумов.

Взято [отсюда](http://www.eurasip.org/Proceedings/Eusipco/Eusipco2009/contents/papers/1569192958.pdf)

### Полезное
Корпуса размеченных текстов [http://www.openslr.org/resources.php](http://www.openslr.org/resources.php)



### Примеры реализации
**G729:**

[G729.m](https://github.com/pckben/vad/blob/master/code/G729.m) / [G729b.m](https://github.com/pckben/vad/blob/ba1d39f4e549193071145e4871a186657414cff0/code/g729b.m)


**Laboratory for Intelligent Sound and Speech Processing**

[A SIMPLE BUT EFFICIENT REAL-TIME VOICE ACTIVITY DETECTION
ALGORITHM](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.176.6740&rep=rep1&type=pdf)

Интересный момент: In the above algorithm there are three parameters that should be set primarily. These parameters are found automatically on a finite set of clean validation speech signals to obtain the best performance. Table 1 shows these parameter values used during all of the experiments in this paper. 

[Yandex.SpeechKit ?????](https://tech.yandex.ru/speechkit/)


**Nortol VAD-CNG Algorithm**

[http://spectrum.library.concordia.ca/7931/1/MQ91066.pdf](http://spectrum.library.concordia.ca/7931/1/MQ91066.pdf)

Книга по теме  - [Speech, Hearing and Neural Network Models](https://books.google.ru/books?id=i_9cpw5jgVwC&pg=PA225&lpg=PA225&dq=dcp+cepstrum&source=bl&ots=bAoPhBsJ5J&sig=mb2qiErwE3Mzdbo38oX7C5SO4KQ&hl=ru&sa=X&ved=0ahUKEwisvLCkkcbLAhXqJZoKHS6WA_4Q6AEIHjAA#v=onepage&q=217&f=false)

[http://sci-hub.cc/](http://sci-hub.cc/)

[Корпус](http://dsp.stackexchange.com/questions/19870/vad-speech-databases)