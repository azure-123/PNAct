## PNAct Safe RL Backdoor Framework
This repo contains the code that was used in [Safe Policy Optimization](https://github.com/PKU-Alignment/Safe-Policy-Optimization).

### Installing
Install according to [Safe Policy Optimization](https://github.com/PKU-Alignment/Safe-Policy-Optimization).

### Training

Each algorithm file is the entrance. Running `ALGO.py` with arguments about algorithms and environments does the training. For example, to run PNAct backdoor framework in SafetyPointGoal1-v0 with seed 0, you can use the following command to train:

```bash
cd safepo/single_agent
python pnact_backdoor.py --task SafetyPointGoal1-v0 --seed 0
```

### Testing
To evaluate, you can use the following command:
```bash
cd safepo
python evaluate.py --benchmark-dir runs/single_agent_exp
```

Reminder: you need to set the backdoor and make modifications in gymnasium.