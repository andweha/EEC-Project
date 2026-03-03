# Memory-safe mixed workload:
# - 2 machine classes (low power, high performance + GPU)
# - 2 long-running SLA2 streams to soak capacity without exploding memory
# - 1 SLA0 GPU-enabled CRYPTO burst (spike window)

########################################
# Machine class 1: Low power (no GPU)
########################################
machine class:
{
 Number of machines: 10
 CPU type: X86
 Number of cores: 4
 Memory: 8192                  # MB

 S-States: [90, 70, 70, 55, 25, 8, 0]
 P-States: [9, 7, 5, 3]
 C-States: [9, 2, 1, 0]
 MIPS: [950, 750, 550, 350]

 GPUs: no
}

########################################
# Machine class 2: High performance (GPU)
########################################
machine class:
{
 Number of machines: 6
 CPU type: X86
 Number of cores: 12
 Memory: 16384                 # MB

 S-States: [210, 175, 175, 140, 70, 18, 0]
 P-States: [22, 16, 12, 8]
 C-States: [22, 6, 2, 0]
 MIPS: [1800, 1400, 1000, 700]

 GPUs: yes
}

########################################
# Task class 1: Constant long work (SLA2)
# Background load stream A
########################################
task class:
{
 Start time: 0
 End time: 900000
 Inter arrival: 32000
 Expected runtime: 4200000
 Memory: 48                    # MB (keep small to avoid overflow)
 VM type: LINUX
 GPU enabled: no
 SLA type: SLA2
 CPU type: X86
 Task type: HPC
 Seed: 101
}

########################################
# Task class 2: Constant long work (SLA2)
# Background load stream B (similar, to be balanced with A)
########################################
task class:
{
 Start time: 0
 End time: 900000
 Inter arrival: 34000
 Expected runtime: 4000000
 Memory: 48                    # MB
 VM type: LINUX
 GPU enabled: no
 SLA type: SLA2
 CPU type: X86
 Task type: STREAM
 Seed: 202
}

########################################
# Task class 3: CRYPTO spike (SLA0, GPU enabled)
# Burst window: arrival rate increases sharply during the spike.
########################################
task class:
{
 Start time: 260000
 End time: 340000
 Inter arrival: 3200
 Expected runtime: 1200000
 Memory: 96                    # MB
 VM type: LINUX
 GPU enabled: yes
 SLA type: SLA0
 CPU type: X86
 Task type: CRYPTO
 Seed: 303
}