# How to instantiate a DSP to do a "Multiply Accumulation"

In order to make sure the synth will use a DSP slice in order to do "a = a + b*c".  
In order to do that, we will create an entity that will be part of our neuron  
In this entity, juste use the macro below   

```vhdl
 Library UNISIM;
        use UNISIM.vcomponents.all;
        library UNIMACRO;
        use unimacro.Vcomponents.all;
        -- MACC_MACRO: Multiple Accumulate Function implemented in a DSP48E
        --             7 Series
-- Xilinx HDL Libraries Guide, version 2014.2
MACC_MACRO_inst : MACC_MACRO
generic map (
   DEVICE => "7SERIES",  -- Target Device: "VIRTEX5", "7SERIES", "SPARTAN6"
   LATENCY => 3,
   WIDTH_A => 25,
   WIDTH_B => 18,
   WIDTH_P => 48)
port map (
   P=>P, --
   A=>A, --
   ADDSUB => ADDSUB, -- 1-bit add/sub input, high selects add, low selects subtract B => B, -- MACC input B bus, width determined by WIDTH_B generic CARRYIN => CARRYIN, -- 1-bit carry-in input to accumulator
   CE => CE, -- 1-bit active high input clock enable
   CLK => CLK, -- 1-bit positive edge clock input
   LOAD => LOAD, -- 1-bit active high input load accumulator enable
   LOAD_DATA => LOAD_DATA, -- Load accumulator input data,
                           -- width determined by WIDTH_P generic
   RST => RST    -- 1-bit input active high reset
);
-- End of MACC_MACRO_inst instantiation
```