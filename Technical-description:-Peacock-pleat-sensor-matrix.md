## Introduction

This sensor matrix with variable electrical resistance uses a Peacock Pleat and layering/assembly and bonding techniques to combine fabric substrates with conductive and piezoresistive materials.
A matrix of conductive material is bonded on two separate layers. A third layer of piezoresistive material is sandwiched between them and the three layers are pleated as one piece.
Each layer has dimensions of 90 x 150mm.

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_pleated_fig1.jpg)

_Figure 1: Pleated peacock pressure sensor matrix, 90 x 150mm (unfolded)_

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/cf6f67510c88bde2011cccba98b3c151e35b7878/figures_structure_illustrations/Sample2_pleated_matrix_sensor_layout.jpg)

_Figure 2: Vizualisation of the sensor layout within the pleated sensor matrix_

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_structure_illustrations/sample2_pleated_technical_visualisation.jpg)

_Figure 2: Vizualisation of the sensor layout within the pleated sensor matrix_

### The Materials

[Shieldex® Techniktex P130+B](https://statex.de/wp-content/uploads/2020/03/ShieldexTechniktexP130B_V.10.pdf) was used for the electrodes on the top and bottom layer. [EeonTex™ LTT-SLPA](https://www.digikey.be/htmldatasheets/production/2077018/0/0/1/eeontex-ltt-slpa.html) was used for the piezoresistive middle layer.

### Process

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_pleated_fig4.jpg)

_Figure 3: Steps of pleating_

Step 1: Conductive matrix positioning
Stripes of conductive material (Shieldex® Techniktex P130+B) are bonded vertically  on one layer of paper silk and horizontally on another.The bonding agent (bondaweb) is first applied to the conductive strips which are then placed on each of the silk layers for 30 seconds at 180°C in a heat press.

Step 2: Pleating layers
One layer of paper silk with conductive patches facing up, one layer of pietzoresistive fabric (EeonTex™ LTT-SLPA) and the remaining layer of silk with the conductive patches facing inwards are introduced into the pleating mould.

Step 2.a: Peacock Pleat pattern
The Peacock pleat is a V-shape fold (P. Jackson, 2011) in which valley and mountain folds alternate in a zigzag structure, similarly to the chevron/miura pleat but differentiating in the proportions of the vertical folds. The result is a pleated structure with rows of V-folds in opposite directions.
A paper mould of the same dimensions as the layers is created with two pieces of elephant hide paper. A peacock pleating pattern is drawn on both pieces of paper and scored to then be folded.

![chevron_peacock](https://user-images.githubusercontent.com/82878870/117529735-188f4400-afd1-11eb-92fe-72b9032e7b38.jpg)
Figure 4: Diagram of Peacock pleating pattern


Step 3: Steaming of the sample
Once the layers are introduced into the mould and secured (string can be used to hold the fabric and mould in place) the piece is wrapped in cotton cloth and steamed for 30 minutes at 125°C.
Once removed from the steamer, allow the sample to cool down before taking it out of the mould.
The folds should hold the three layers together, enabling the functionality of the sensor matrix.



## Measurements


### Measurement set-up

[![Sample 1, woven](https://raw.githubusercontent.com/Pleated-Electronics/Folding-Residencies-2020/main/videos_measurements/videos_measurements_snapshots/sample2_pleated_snapshot.jpg)](https://vimeo.com/manage/videos/544970536 "Sample 2 - Click to Watch!")

Figure 5: Testing the pleated sensor matrix (click image to access video)

To gain an initial understanding of the functionality of the pleated sensor matrix, the nine pressure points were connected to an Arduino Uno microcontroller using a matrix circuit (see https://www.kobakant.at/DIY/?p=7943). To activate pressure reading, the sample was pulled out and pushed back three times, focusing one move on the top, one in the middle, and one on the bottom. This is shown in the Figure 5. Difference in pressure (and therefore electrical resistance) was recorded as raw data coming from the analog pins of the microcontroller, varying in numbers between 0 and 1023. As the aim of this measurement was to gain a first understanding, no further circuit modification or data processing was done.

## Results

![](https://raw.githubusercontent.com/Pleated-Electronics/Folding-Residencies-2020/main/figures_R_measurements/static/sample2.jpg)

Figure 6: Static results from testing the pleated sensor matrix

Results of measurements are shown in Figure 6, demonstrating high responsiveness and repeatability for all sensing points. 




