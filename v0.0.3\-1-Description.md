<h4>Release</h4>

https://github.com/nick-falco/eat/releases/tag/v0.0.3-1

<h4>Overview</h4>

Implementation of BEAM algorithm as described in EAT 3. Processes will not begin on the next highest beam level until it is completely full.

<h4>Algorithm</h4>

[v0.0.3-1 Algorithm](https://github.com/nick-falco/eat/blob/main/eat/static/algorithms/Beam_Algorithm_v0_0_3_1.pdf)

<h4>Parameters</h4>

| Parameter | Parameter Alias | Description | Default|
|-----------|-----------------|-------------|--------|
| --help | -h | Show help message and exit | |
| --version | | Show program version and exit | |
| --verbose | --v | Print verbose output | |
| --print-summary | --ps | Print a summary of the algorithms result | |
| --algorithm| -a | EAT algorithm to run {DDA,BEAM} | "DDA" |
| --groupoid | -g | Groupoid operation matrix | _random_ |
| --target-ternary-descriminator | -tdt | Ternary descriminator target output | _default_ |
| --target-random | -trt | Random target output | |
| --target | -t | Custom target output | |
| --target_free_count| -tfc | Number of target values to force to accept any input value | 0 |
| --term-variables | -tv | Term variables to use | x y z |
| --male-term-generation-method | -mtgm | Method to use for generating male terms {GRA, random-12-terms}. Choose from 'GRA' and 'random-12-terms'. The 'GRA' option randomly creates a male term using the Gamblers Ruin Algorithm. The 'random-12-terms' method randomly selects a term from the set of 12 one and two variable terms | "GRA" |
| --min-term-length | -mintl | Minimum length of a randomly generated term | |
| --max-term-length | -maxtl | Maximum length of a randomly generated term | |
| --probability | -p | For GRA random term generation specify the probability of growing the random term. Must be a number between 0 and 1. | 0.3 |
| --beam-width | --bw | Width of the beam | 1 |
| --beam-timeout | --bto | The maximum amount of time (sec) to spend searching for all nodes at a specific beam height. After this time, the program will continue to search until it has at least one valid female term at the current beam height|  |
| --include-validity-array | --iva | Whether to include validity array in verbose log output | False |


<h4>Select Examples</h4>

Run BEAM algorithm with verbose output on using a 4 element groupoid and the left-array (LT) as the target:
```
python3 runeat.py -a BEAM -g 2 2 3 3 0 0 0 2 1 1 2 1 0 1 0 3 -t 1,3 2,3 0,1,2 0,3 1,3 1,3 1,3 1,3 1,3 1,3 1,3 1,3 1,3 1,3 1,3 1,3 2,3 2,3 2,3 2,3 1,3 2,3 0,1,2 0,3 2,3 2,3 2,3 2,3 2,3 2,3 2,3 2,3 0,1,2 0,1,2 0,1,2 0,1,2 0,1,2 0,1,2 0,1,2 0,1,2 1,3 2,3 0,1,2 0,3 0,1,2 0,1,2 0,1,2 0,1,2 0,3 0,3 0,3 0,3 0,3 0,3 0,3 0,3 0,3 0,3 0,3 0,3 1,3 2,3 0,1,2 0,3 -ps -v
```

Run BEAM algorithm using a 4 element groupoid, ternary descriminator target, beam width of 5, and a beam timeout of 5 seconds:
```
python3 runeat.py -a BEAM -g 2 2 3 3 0 0 0 2 1 1 2 1 0 1 0 3 -tdt -bw 5 -bto 5 -ps -v
```

