# Design_and_Simulate_the_Memory_Design_using_verilog_HDL
# EXP NO:5. Design-and-Simulate the-Memory-Design-using-Verilog-HDL
# Aim 
To design and simulate a RAM,ROM,FIFO using Verilog HDL, and verify its functionality through a testbench in the Vivado 2023.1 environment. 

# Apparatus Required 
Vivado 2023.1 

# Procedure
1. Launch Vivado 2023.1 Open Vivado and create a new project.
2. Design the Verilog Code Write the Verilog code for the RAM,ROM,FIFO
3. Create the Testbench Write a testbench to simulate the memory behavior. The testbench should apply various and monitor the corresponding output.
4. Create the Verilog Files Create both the design module and the testbench in the Vivado project.
5. Run Simulation Run the behavioral simulation to verify the output.
6. Observe the Waveforms Analyze the output waveforms in the simulation window, and verify that the correct read and write operation.
7. Save and Document Results Capture screenshots of the waveform and save the simulation logs. These will be included in the lab report.

# Code
# RAM
# Verilog code
```
module ram (
    input clk,
    input we,
    input [3:0] addr,
    input [7:0] data_in,
    output reg [7:0] data_out
);

reg [7:0] mem [0:15];

always @(posedge clk) begin
    if (we)
        mem[addr] <= data_in;
    else
        data_out <= mem[addr];
end

endmodule
```

# Test bench
```
module ram_tb;

reg clk;
reg we;
reg [3:0] addr;
reg [7:0] data_in;

wire [7:0] data_out;

ram uut (
    .clk(clk),
    .we(we),
    .addr(addr),
    .data_in(data_in),
    .data_out(data_out)
);

// Clock generation
always #5 clk = ~clk;

initial begin
    clk = 0;
    we = 0;
    addr = 0;
    data_in = 0;

    // Write 25 to address 0
    #10;
    we = 1;
    addr = 4'd0;
    data_in = 8'd25;

    // Write 50 to address 1
    #10;
    addr = 4'd1;
    data_in = 8'd50;

    // Write 75 to address 2
    #10;
    addr = 4'd2;
    data_in = 8'd75;

    // Stop writing
    #10;
    we = 0;

    // Read address 0
    addr = 4'd0;
    #10;

    // Read address 1
    addr = 4'd1;
    #10;

    // Read address 2
    addr = 4'd2;
    #10;

    $finish;
end

initial begin
    $monitor("Time=%0t | WE=%b | Address=%d | Data_In=%d | Data_Out=%d",
             $time, we, addr, data_in, data_out);
end

endmodule
```
# output Waveform
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/705c289d-243a-4432-9d9b-fabeef568191" />

# ROM
# write verilog code for ROM using $random
```
module rom(
    input        clk,
    input        we,          // Write Enable
    input        re,          // Read Enable
    input  [11:0] address,    // 12-bit address: 0 to 4095
    input  [7:0]  data_in,    // 8-bit input data
    output reg [7:0] data_out // 8-bit output data
);

    // 4 KB memory = 4096 locations × 8 bits
    reg [7:0] memory [0:4095];

    // Write operation
    always @(posedge clk) begin
        if (we)
            memory[address] <= data_in;
    end
// Read operation
    always @(*) begin
        if (re)
            data_out = memory[address];
        else
            data_out = 8'bz;
    end

endmodule
```
# Test bench
```
module tb_rom;

    reg        clk;
    reg        we;
    reg        re;
    reg [11:0] address;
    reg [7:0]  data_in;

    wire [7:0] data_out;

    // Instantiate DUT
    rom DUT (
        .clk      (clk),
        .we       (we),
        .re       (re),
        .address  (address),
        .data_in  (data_in),
        .data_out (data_out)
    );
// Clock generation
    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end

    // Test procedure
    initial begin

        // Initialize signals
        we      = 0;
        re      = 0;
        address = 12'd0;
        data_in = 8'd0;
 // -------------------------------
        // WRITE OPERATION
        // -------------------------------

        // Write 55H into address 100
        #10;
        we      = 1;
        address = 12'd100;
        data_in = 8'h55;

        #10;
        we = 0;

        // Write AAH into address 200
        #10;
        we      = 1;
        address = 12'd200;
        data_in = 8'hAA;

        #10;
        we = 0;
 // Write FFH into last address
        #10;
        we      = 1;
        address = 12'd4095;
        data_in = 8'hFF;
        #10;
        we = 0;
        // -------------------------------
        // READ OPERATION
        // -------------------------------
        // Read address 100
        #10;
        re      = 1;
        address = 12'd100;
        #5;
        $display("Address = %d, Data = %h", address, data_out);
        // Disable read
        #10;
        re = 0;
        #10;
        $finish;
    end
endmodule
```
# output Waveform
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/d9683b95-3c38-4deb-a5ef-5a78282bb1e8" />

# FIFO
# write verilog code for FIFO
```
module fifo (
    input clk,
    input rst,
    input wr_en,
    input rd_en,
    input [7:0] data_in,
    output reg [7:0] data_out,
    output full,
    output empty
);

reg [7:0] mem [0:7];
reg [3:0] wr_ptr;
reg [3:0] rd_ptr;
reg [3:0] count;

assign full  = (count == 4'd8);
assign empty = (count == 4'd0);

always @(posedge clk or posedge rst) begin
    if (rst) begin
        wr_ptr   <= 4'd0;
        rd_ptr   <= 4'd0;
        count    <= 4'd0;
        data_out <= 8'd0;
    end
    else begin

        // Write operation
        if (wr_en && !full) begin
            mem[wr_ptr] <= data_in;
            wr_ptr <= wr_ptr + 1'b1;
        end

        // Read operation
        if (rd_en && !empty) begin
            data_out <= mem[rd_ptr];
            rd_ptr <= rd_ptr + 1'b1;
        end

        // Count update
        case ({wr_en && !full, rd_en && !empty})
            2'b10: count <= count + 1'b1;
            2'b01: count <= count - 1'b1;
            default: count <= count;
        endcase
    end
end

endmodule
```
# Test bench
```
module fifo_tb;

reg clk;
reg rst;
reg wr_en;
reg rd_en;
reg [7:0] data_in;

wire [7:0] data_out;
wire full;
wire empty;

fifo uut (
    .clk(clk),
    .rst(rst),
    .wr_en(wr_en),
    .rd_en(rd_en),
    .data_in(data_in),
    .data_out(data_out),
    .full(full),
    .empty(empty)
);

// Clock generation
always #5 clk = ~clk;

initial begin

    clk = 0;
    rst = 1;
    wr_en = 0;
    rd_en = 0;
    data_in = 8'd0;

    // Reset
    #10;
    rst = 0;

    // Write 10
    #10;
    wr_en = 1;
    data_in = 8'd10;

    #10 data_in = 8'd20;
    #10 data_in = 8'd30;
    #10 data_in = 8'd40;
    #10 data_in = 8'd50;

    // Stop writing
    #10;
    wr_en = 0;

    // Read data
    #10;
    rd_en = 1;

    #10;
    #10;
    #10;
    #10;
    #10;

    // Stop reading
    rd_en = 0;

    #20;
    $finish;
end

initial begin
    $monitor("Time=%0t | Reset=%b | Write=%b | Read=%b | Data_In=%d | Data_Out=%d | Full=%b | Empty=%b",
             $time, rst, wr_en, rd_en, data_in, data_out, full, empty);
end

endmodule
```
# output Waveform
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/53baeb28-6238-4539-8bdc-7d295541839b" />

# Conclusion
The RAM, ROM, FIFO memory with read and write operations was designed and successfully simulated using Verilog HDL. The testbench verified both the write and read functionalities by simulating the memory operations and observing the output waveforms. The experiment demonstrates how to implement memory operations in Verilog, effectively modeling both the reading and writing processes.
