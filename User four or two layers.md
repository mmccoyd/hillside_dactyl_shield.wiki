# Four or two layer PCB

The board is designed as a four layer board
    for reliable SPI connection to the LEDs or display
    without spurious emissions.
But it can be fabricated as a two layer board
    with full connections but more spurious signal noise and emissions. 
As a keyboard it should work just fine either way.
But other devices nearby may notice what the two layer version is doing
    from its greater electronic pollution.

Building as a two layer board reduces the fabrication cost
  from around \$50 to around \$12, for small batches.
Adding PCBA still adds $37 or more to that.

## Layer count indicator

You can see if a board was build with two or four layers by looking
    about the MCU area.
The outer silkscreen is removed to show the bare PCB material in two bars
  on the front and back.
Between the bars, the outer copper layers are removed.
On a two layer board, a light placed on the back of the board
  should shine clearly through two clear bar-shaped areas.
On a four layer board, the light should shine clearly through only one bar,
  as the inner copper layers cover one bar but not both.
