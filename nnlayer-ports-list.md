## Port mapping
The vhdl structure we retrieved was kinda tricky about port mapping.

In this table, we try to explain how everything
is mapped.

|First Fifo| Input Fifo  | nnlayer  | Output Fifo  | fsm  | neuron  |
|---|---|---|---|---|---|
|               | fifo_out_data | data_in        |              |                 |  data_in        |
| fifo_out_data |               | write_data     |              |                 |  write data     |  
|               | fifo_out_ack  | data_in_ready  |              | ctrl_accu_add   | ctrl_accu_add (via distribuf)  |
| fifo_out_ack  |               | write_ready    |              | ctrl_we_valid   | ctrl_we_valid (via distribuf)  |
|               | fifo_out_rdy  | data_in_valid  |              | sensor_we_valid |                 |
| fifo_out_rdy  |               | write_enable   |              | sensor_we_valid |                 |
|               |               | write_mode     |              | fsm_mode        |                 |
|               |               | data_out       | fifo_in_data |                 | sh_data_out (of first neuron)  |
|               |               | data_out_valid | fifo_in_ack  |  out_fifo_in_ack|                 |
|               |               | out_fifo_room  | fifo_in_cnt  | out_fifo_in_cnt |                 |
|          |          | end_of_frame  |          |          |          |