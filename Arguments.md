WIP doc

# Extra arguments

Extra arguments are common for encoding and decoding

 - `selective` - Skip some DCT coefs for JPEG
 - `depth` - Depth (least bit to use) [default: 0]
 - `bits` - Number of bits per single image unit (pixel/DCT coef) [default: 1]
 - `jpeg-comp` - JPEG component index
 - `max-step` - Overwrite calculated max step

## `selective`

So usually JPEG DCT coefs are something like this

![image](https://github.com/vvh413/s739/assets/47791420/523647be-8bcd-4e43-8b95-5152c1b8e942)

Here the top-left value is the DC coefficient which is actually the average value for block and changes in it will affect all pixels of block. Also there are many of zero values, which are effectively compressing by Huffman algorithm.

So, `selective` argument is about skipping DC coef and zeros. Also if we write 0 to coef with value 1, we will get 0, so `selective` also skips values 1 (or `bits << depth`). In theory, it should be better, less affects visual and size of file, but greatly reduces the container capacity.

## `depth`

## `bits`

## `jpeg-comp`

## `max-step`

