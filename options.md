# Optional and advanced functions

These functions are not required for mainstream operation but may be useful in some circumstances.

They have not been tested as rigorously as mainstream code.

Page references are to the TLV320AIC3104 datasheet, Feb 2021.

V1.5

 setPll() has an additional argument: q = 2
 
	breaking change return value is now bool and true if successful.

## PLL

Using BCLK as a master clock source may be beneficial in some circumstances. Once such case is where MCLK jitter produces additional out of band output noise.

There are two ways of setting the PLL parameters:
- using `setPllClkIn(samplerate)` to automatically generate and store the values.
- providing PLL parameters explicitly with `setPll(clk, p, r, j, d, q = 2)`

Not that pll.q is not 

Once the parameters have been set, the PLL is enabled with `enablePll(enable, codec)`. The `codec` parameter is deprecated, as all CODECs will share the same sample rate, clock source and PLL parameters.


## Examples
- Basic operation with PLL





