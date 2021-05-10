## Introduction

The chirimen sensor matrix is a triple-layer pleated fabric woven on a 24-shaft handloom. Conductive yarn runs vertically and horizontally through the top and bottom layers of the matrix respectively, and they are separated by a layer of piezoresistive yarn. The pleats created by the chirimen and weave structure cause the three layers to nest together without making direct contact when the cloth is in its resting state. When pressure is applied, contact between the top and bottom layers is formed via the piezo-resistive layer.

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_woven_fig1.jpg)

_Figure 1: A completed woven chirimen sensor matrix_




![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/cf6f67510c88bde2011cccba98b3c151e35b7878/figures_structure_illustrations/Sample1_woven_matrix_sensor_layout.jpg)

_Figure 2: Vizualisation of the sensor layout within the chirimen sensor matrix_

### The Material
Chirimen is a high-twist silk yarn using predominantly in Japanese kimono weaving. It is coated in sericin, which is a protein created by the silkworm and which locks the high twist in place, making the yarn easy to weave with. Once the cloth has been woven, the sericin coating is removed and the twist in the chirimen is released, causing the cloth to pucker and gather, in accordance with the weave structure used.

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_woven_fig3.jpg)

_Figure 3: The materials for a chirimen sensor matrix (from left to right: overlocking thread or linen, Nm piezoresistive yarn, silver yarn, chirimen “S” twist, chirimen “Z” twist)_

### The Set-Up
The warp is threaded in a two-block draft on the loom, where on shafts 1-12 the three layers are woven together as one cloth and on shafts 13-24 the warp is separated into the three layers of the sensor matrix.

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_woven_fig4.jpg)

_Figure 4: The threading plan for a woven chirimen sensor matrix_

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_woven_fig5.jpg)

_Figure 5: The lifting plan for a woven chirimen sensor matrix_

### The Warp
The top layer of the warp is wound in linen or cotton, with two strands of silver yarn running vertically through the top layer of each pleat. The middle layer consists entirely of piezoresistive yarn, and the bottom layer is wound in linen or cotton.

_add suppliers_

### The Weft
The weft is woven using a combination of S- & Z-twist chirimen. Three rows are woven in S-twist (one row for each of the three layers of the matrix), followed by three rows of Z-twist. This is repeated until you reach the desired location for the sensor matrix connection, and then silver yarn is substituted in place of the chirimen for the bottom layer.

### The Structure
Shafts 1-12 use a stitched, triple-layer, 4-end satin weave, which results in a densely-packed single cloth. Shafts 13-24 use a non-stitched, triple-layer 4-end sateen weave, which results in three independent layers of cloth that form a vertical tube as the cloth is woven.

![technical illustration of woven structure](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/db0f6f44af3893aaf18fce7565b87fcba1115dc8/figures_structure_illustrations/Sample1_woven_sensor_matrix_technical_illustration.jpg)

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_woven_fig6.jpg)

_Figure 6: Visualisation of the three layers of the chirimen sensor matrix_

### Finishing
When weaving on the loom, the sample will be stiff the warp ends will be comfortably spaced apart from each other and the sample will lie flat. To finish the cloth and form the pleats, bring a large pot of tap water to 90°C and add 3g of bicarbonate of soda for each litre of water used. Boil the woven cloth at 90°C for three hours, rinsing occasionally to remove the stiff sericin coating from the chirimen. Rinse fully, then boil in a mixture of tap water and handwash detergent for one hour. Rinse once more, then air dry.

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_woven_fig7.jpg)

_Figure 7: Chirimen sensor matrices before being contact with the finishing bath (above) and after (below)_

[![Sample 1, cooking](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_woven_fig8.jpg)](https://vimeo.com/544552781 "Sample 1 - Click to Watch!")

_Figure 8: Chirimen sensor matrices being added to the finishing bath_

## Measurements

### Measurement setup

The chirimen sensor matrix was connected to six connection points along the top layer and six connection points along the bottom layer, allowing for a total of 36 sensors to be tested simultaneously. Each top layer connection was fed into a separate digital pin of an Arduino Uno, and each bottom layer connection was fed into a separate analogue pin.

To gain an initial understanding of the general performance of the sample and to determine the collective responses of the connected 36 sensors, the sensor matrix was pressed with one finger in three points, diagonally crossing the sample (see Fig.9). Figure 10 shows the sensing points with the most distinct responses, demonstrating a clear separation between the three pressure areas. The proximity of the sensors to each other indicated a relational effect, resulting in a high-resolution reading. 

[![Sample 1, woven](https://raw.githubusercontent.com/Pleated-Electronics/Folding-Residencies-2020/main/videos_measurements/videos_measurements_snapshots/sample1_woven_snapshot.jpg)](https://vimeo.com/manage/videos/541209759 "Sample 1 - Click to Watch!")

Figure 9: Testing the chirimen sensor matrix (click image to access video)

![](https://raw.githubusercontent.com/Pleated-Electronics/Folding-Residencies-2020/main/figures_R_measurements/static/sample1.jpg)

Figure 10: Static results from testing the chirimen sensor matrix

### Results and Discussion

All three pressure points are distinguishable, as seen in Figure 10. (are they??? give more info...)

Pressure point 1 activated sensors **x, x, x, and x**. Pressure point 2 activated sensors **x, x, x,** and pressure point 3 activated sensors **x, x, x. **
The measurements (at this point) can only indicate trends, as the inherently varying differences in electrical resistance of the textile were not compensated with hardware or data processing.

There are a number of sensors not reacting at all, notably close to the edges and corners of the sample. This may be attributed to the small size of the textile swatch and resulting inconsistencies in the finishing process. Other sensors did not react with sufficient difference in R. This may be resolved by changing the second (constant) resistor value in the voltage divider circuit.

### Discussion

_discuss the results:_
_textile results, sensor results, movement results,..._

