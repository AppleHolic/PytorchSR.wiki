## Title : Improving speech recognition by revising gated recurrent units

---

#### Main Contrubutions
1. GRU 에서 reset gate 없이 update gate만으로 만듦 MGRU(Minimal GRU)
    - 이전의 정보를 작게 적용해야 할 때는 reset + update의 값이 작게, 반대의 경우에는 크게 나옴.
    - *for instance observable at the boundary between a vowel and a fricative, completely resetting the past memory can be harmful.*
    - 실제 분포를 찍어보아도 time step 별로 비슷한 유형을 보임.

2. next step으로의 activation function을 tanh -> relu로 수정


#### System Details
1. Bidirectional RNN + 4~5 stack, 375-607 hidden nodes (dataset마다 다르게 적용)
2. Long term dependency 관련 Recurrent Dropout
    - issue by sharing the same dropout mask across all the time steps
3. 초기화 : 
    - feedforward connection : glorot
    - recurrent weight : orthogonal

4. 데이터 :
    - sentence들을 그 길이에 대해 ascending order로 정렬
    - starting from the shortest utterances
    - minibatch size 8

5. Curriculum learning strategy [41] which has been shown to improve the performance and to ensure numerical stability of gradients

6. Optimizer 관련:
    - Adam, 22 epoch, 
    - lr 0.0013, 일정 threshold만큼의 성능 향상 없을 때 lr을 반으로 줄임.

7. 39 MFCC, 40 mel-filterback, 40 fMLLR features derived by a Speaker Adaptive Training (SAT), feature vector는 10ms마다 25ms의 frame단위로 계산됨.
