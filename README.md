Put these files in code/capstone/riscv, set MODULE = test_smoke,test_final in its Makefile, and run from code/:

make -C capstone/riscv SIM=icarus

The default seed is 0xC0FFEE, set in test_final.py. To use another seed, add SEED=<value> to the command.
