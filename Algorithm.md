WIP doc

# Algorithm

Basically s739 uses LSB algorithm with some additional modifications. For JPEG container it is JSTEG algorithm, but actually it is the same LSB on JPEG DCT coefficients.

## PNG

PNG is lossless format, so we can use image pixels to hide data. We have three or four bytes per pixel, for RGB and for ARGB respectively. Each byte is storing unit for our data. For now let's assume that we can hide only one bit per storing unit, other possibilities are described in [Arguments](../Arguments) section.