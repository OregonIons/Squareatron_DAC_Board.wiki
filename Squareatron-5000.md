This wiki describes the [Oregon Ions](https://github.com/OregonIons) programmable ultra-low AM noise rf source.

The Squareatron 5000+ consists of a Squareatron 5000 board, a DAC add-on board, and an aluminium case.

The v1.0 Squareatron board was originally designed by the [Oxford Ion Trap Group](https://github.com/OxfordIonTrapGroup) and can be found [here](https://github.com/OxfordIonTrapGroup/Squareatron-5000).  This project uses the v1.1 version modified by Oregon that can be found [here](https://github.com/OregonIons/Squareatron-5000).  Hopefully we'll eventually merge these changes.

The DAC add-on board is [this repository](https://github.com/OregonIons/Squareatron_DAC_Board) and the CAD files for the case can be found [here](https://github.com/OregonIons/Squareatron_Box).

Shown below are the schematic diagrams for the Squareatron and the DAC tuning board that can be used for reference and will be referred to for the changes that have been made.
![](https://user-images.githubusercontent.com/44310870/94477583-f7d35600-0186-11eb-95c2-89c9800048b2.png)
![](https://user-images.githubusercontent.com/44310870/94478243-dde64300-0187-11eb-9bc6-a1fdaa91c469.png)

#  Squareatron setup
Every squareatron has had some modifications made to the squareatron to connect to the DAC tuning board. The squareatron is not ready to use out of the box and a couple adjustments have been made to enable operation. Detailed in this section is all of the changes that have been made.

## Input filtering
The squareatron has some initial filter that has to be set. Initially all of the jumpers are populated which results in the board shorting.

![](https://user-images.githubusercontent.com/44310870/94478676-7250a580-0188-11eb-9469-08aee98d77f3.PNG)


The filtering specifications are: 
![](https://user-images.githubusercontent.com/44310870/94478890-c065a900-0188-11eb-98b7-21235fc37e8a.png)
Every board in production has R7 and R8 removed to set FLTA: High and FTLB: Low

## Differentiating Tune and Reference Voltage

# Available Boards

Shown in the table below is all of the boards that have finished testing and are ready for use


| Serial Number | Band Pass Filter |Input current | Power Dissipated | DAC range | Tuning Range |
| ------------- | ------------- |------------- | ------------- |------------- | ------------- |
| SQTD+00 | SXBP-29  |||||
| SQTD+01 | SXBP-29  |||||
| SQTD+02  | SXBP-29  |||||
| SQTD+03 | SXBP-29  |||||

# DAC Programming
The DAC on board is a the [AD5541](https://www.analog.com/media/en/technical-documentation/data-sheets/AD5541_5542.pdf) 16-bit DAC.
Initial testing of this device was done by bit-banging TTL pulses on the [DIO_RJ45](https://github.com/sinara-hw/DIO_RJ45/wiki) from Sinara.

![](https://user-images.githubusercontent.com/44310870/94481777-20f6e500-018d-11eb-8b47-0f4be839e22c.PNG)