WIP doc

# Algorithm

Basically s739 uses LSB algorithm with some additional modifications. For JPEG container it is JSTEG algorithm, but actually it is the same LSB on JPEG DCT coefficients.

## PNG

PNG is lossless format, so we can use image pixels to hide data. We have three or four bytes per pixel, for RGB and for ARGB respectively. Each byte is storing unit for our data. For now let's assume that we can hide only one bit per storing unit, other possibilities are described in [Arguments](Arguments) section.

## JPEG

![image](https://github.com/vvh413/s739/assets/47791420/3bd14b0a-0df8-4685-ba95-bd091b467445)

## LSB

![image](https://github.com/vvh413/s739/assets/47791420/b879575a-8372-4762-b009-9ed2b56f1bd2)


