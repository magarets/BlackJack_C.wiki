# hi there?
# This is Black-Jack

## 목차
## 1. 개요

## 2. 새로 만들 알고리즘의 설계도
* 2-0. 블랙잭 게임의 룰
* 2-1. 알고리즘
* 2-2. 로직(순서도)

## 3. 수정/추가된 기능 목록
* 3-1. 기능목록
* 3-2. 실행결과
<br><br>
***
<br><br>
## 1. 개요
최근에 가장 수면위로 떠오르는분야인 [인공지능]과 관련하여, 사람(사용자)과, cpu(인
공지능)의 대결을 많이 보셨을 겁니다.
저는 수 많은 게임의 대결 중, 쉬우면서도 재밌는 BlackJack 게임을 이용하여 인공지 능을 구현해 보았습니다.
딥러닝과 강화학습을 하려면 많은데이터가 필요하지만, 저한테는 그런 데이터도없고, 블랙잭이라는 게임자체가 워낙 쉬운게임이라 필요없다고 판단하여 딥러닝과 강화학습 없이 오직 알고리즘만으로 인공지능을 구현해 보았습니다.

## 2. 새로만들 알고리즘의 설계도
* 블랙잭 게임의 룰
0. ACE카드는 1과 11의 숫자중 하나를 선택할 수 있다.
0-1. King, Jack, Queen 은 모두 10으로 계산한다.
0-2. 카드팩은 1팩만 사용하여 총 52장의 카드로 게임을 한다.
1. 플레이어와 딜러(cpu)는 처음에 카드를 두 장 받는다.
1-1. 딜러와 플레이어는 각각 받은 두 장중 한장의 카드를 open 한다. (선택가능)
2. 플레이어와 딜러는 카드의 합이 21이 넘지않는 한 계속 카드를 받거나, 안받을 수 있다.
-> 원래의 룰에서는 딜러는 카드의 합이 17이 될때까지는 무조건 카드를 뽑아야하며, 17이 넘는다면 카드를 더이상 뽑지 못합니다.
3. 플레이어와 딜러중 카드의 합이 21과 가장 가까운쪽이 승리하며, 플레이어가 승리할시 배 팅금의 2배를 받고, 딜러가 승리할 시 플레이어의 배팅금을 회수한다.
4. 플레이어와 딜러의 카드의 합이 같으면 무승부 처리한다.
<br>이외에도 실제 카지노의 블랙잭에서는 6팩(312장의 카드)으로 게임을 시작하고, insuarance, Split 등의 많은 규칙이 존재하지만, 편의상 위의 규칙만 정의하도록 하겠습니다.

## 2-1. 알고리즘
우선 제가 구현해야 할 알고리즘의 목표는 다음과 같습니다.
게임을 하는건 플레이어의 시점이지만, '무조건 딜러가 이기게 끔 설계해야' 한다는 것 입니 다.
딜러의 시점으로 플레이어의 카드를 예측하는 알고리즘을 작성하였습니다. 1. 딜러와 플레이어가 모두 각각 2장의 카드를 받습니다.
딜러와 플레이어는 각각 카드 한 장을 오픈합니다.
-> 52장의 카드 숫자를 담은 배열을 생성 한 뒤, 본인카드 두 장을 제외합니다.
2. 이후 무조건 딜러부터 카드를 한 장 받습니다.
하지만 여기서 남은 48장의 카드중 한 장을 더 받아서 본인의 카드의 합이 21이 넘는 확률을 구한 뒤, 해당 확률이 50%가 넘지 않는다면 카드를 한 장더 뽑습니다.
-> 이때 받은 한 장의 카드를 남은 48장의 카드배열에서 제외합니다.
3. 플레이어의 카드는 모르는상태입니다만, 만일 플레이어가 카드한장을 더 받는다면 남은 47 장의 카드 중에서 다시 2번 알고리즘을 반복합니다.
3-1. 플레이어의 카드 3장을 예측하는 알고리즘을 구현합니다.
딜러의 카드를 제외, 플레이어의 카드갯수를 조합하여 플레이어의 카드의 합이 (1)딜러의 카드 의 합보다 높을 확률과 (2)딜러의 카드합보다 낮을확률을 구합니다.
이후, 플레이어의 카드합이 딜러의 카드합보다 높을 확률이 딜러의 카드합보다 낮을확률보다 높다면. 그리고 딜러가 카드를 뽑았을 때 21을 넘을 확률이 50% 초과라면 딜러는 Surrender(경기 포기) 선언을 합니다. 만일 딜러가 카드를 뽑았을 때 21을 넘을확률이 50%이 하라면 경기를 진행합니다.
여기서 정의해야 할 알고리즘은 크게 () 가지입니다.
1. (전체 카드의 합) 21 - (딜러가 현재 가지고있는 카드 합) = X를 구합니다. 여기서 X는 카 드덱에서 카드를 1장 드로우했을 때, 나올 수 있는 수의 최댓값입니다.
2. 플레이어의 공개된 카드 1장을 제외한 나머지 카드갯수를 조합해서 나올수 있는 평균 everage_P를 구합니다.
3. everage_P와 X를 비교해서 X가 더 크다면 딜러(cpu)는 카드를 드로우합니다.
3.1 이때 카드덱의 남은카드의 평균 everage_D 보다 X가 더 작다면 딜러는 카드를 드로우하 지 않습니다.
-> 카드를 드로우했을 때 21이 넘으면 게임에서 지기때문입니다.

## 3-1. 구현 알고리즘 (추가한 기능)


# Start.c
```C
int max(x, y) {
    if(x>y) return 1;
    else return 0;
}
```
플레이어 덱 카드의 총 합과, 딜러 덱 카드의 총 합중 큰수를 return합니다.

```C
int ExitGame() {
    int dCardSum;
    int pCardSum;

    dCardSum = SumCard(D.Dealer, Point.Dealer);
    pCardSum = SumCard(D.Player, Point.Player);


    printf("---최종 점수---\n");
    printf("딜러 : %d\n", dCardSum);
    printf("플레이어 : %d\n", pCardSum);
    if(max(dCardSum, pCardSum)) printf("딜러 승!");
    else printf("플레이어 승!");
    return 1;

}
```
플레이어와 딜러 모두 카드를 더이상 드로우하지 않을 때 게임을 종료하고 최종적으로 승자 를 출력해주는 함수입니다.

```C
int Over21Check() {
    int dCardSum;
    int pCardSum;

    dCardSum = SumCard(D.Dealer, Point.Dealer);
    pCardSum = SumCard(D.Player, Point.Player);
    if(pCardSum > 21) return 1;
    if(dCardSum > 21) return 2;
    else return 0;
}
```
플레이어와 딜러의 매 턴이 끝날때마다 덱의 합이 21이 넘는지 검사를 하는 함수입니다.

```C
void start(char *DECK){

    srand((unsigned)time(NULL));

    int sum_d = 0, sum_p = 0;
    int Round = 1, round_D = 1, round_P = 1, is_Stand = 0, result = 0;
    int DeckCardCount; // 지역변수. 덱의 남은 카드의 갯수를 나타냄.

    // 카드 체크배열 초기화 //
    for(int i=0; i<SIZE; ++i){
        D.Check[i] = 1; //해당 카드가 사용됬는지 확인
    }

    DeckCardCount = SIZE; // 덱에 남은 카드갯수

    // 게임시작 //
    Point.Dealer = 0; // 딜러의 index 위치
    Point.Player = 0; // 플레이어의 index 위치
    // 맨처음 카드 2장 드로우 //
    for(int i=0; i<2; ++i) {
        D.Dealer[Point.Dealer++] = DECK[choiceCard(--DeckCardCount)]; // 덱의 남은카드개수를 인자값으로 choiceCard()를 호출-
        D.Player[Point.Player++] = DECK[choiceCard(--DeckCardCount)]; // 랜덤번호 배열의 인덱스값에 있는 DECK의 값을 배열로 넘겨줌
    } // index 0, 1에 카드 2장 저
    // ... //

    /*          여기까지가 맨 처음 게임세팅             */

    /*      이제부터 한장씩 드로우 or 스테이 정하기       */

    int isDrawOrStay; // 플레이어의 선택을 저장하는 변수
    int isDealerPick; // 딜러의 선택을 저장하는 변수
    int isPlayerPick;
    int checkDealerPick = 0; // 한번만 저장. 딜러가 선택을 하지 않았다면 플레이어가 선택하지 않을때까지 플레이어는 선택가능
    isDealerPick = 0;
    isPlayerPick = 0;

    while(1) {
    printGame(DeckCardCount, Point.Dealer, Point.Player); // 게임화면 출력
    isDrawOrStay = 0;

        if(Over21Check() == 1) {
            printf("\nPlayer Deck OverFlow 21!");
            printf("\n딜러 승리!");
        }
        if(Over21Check() == 2) {
            printf("\nDealer Deck OverFlow 21!");
            printf("\n플레이어 승리!");
        }


        // 플레이어 선택 //
        if(isPlayerPick == 0) {
            while (1) {
                printf("\n[Player] Draw(1) or Stay(2) ");
                scanf("%d", &isDrawOrStay);

                if (isDrawOrStay == 1) {
                    printf("[플레이어 카드 드로우]\n");
                    D.Player[Point.Player++] = DECK[choiceCard(--DeckCardCount)];
                    break;
                }
                if (isDrawOrStay == 2) {
                    isPlayerPick = 1;
                    break;
                }
            }
        }
        else if(checkDealerPick == 1) {
            if(ExitGame()) break;
        }
        // 딜러 선택 //
        // 직접 선택이 아닌, 인공지능 알고리즘 구현 //

        isDealerPick = 0; // 초기화
        if(checkDealerPick == 0) // 딜러가 카드를 안받는다 하기 전까지
            isDealerPick = DealerCard(DECK, DeckCardCount, Point.Dealer, D.Player[0]); // 딜러가 카드를 선택하는 알고리즘

        if(isDealerPick == 1) {
                printf("[딜러 카드 드로우]\n");
                D.Dealer[Point.Dealer++] = DECK[choiceCard(--DeckCardCount)];
                continue;
        }
        else {
            checkDealerPick = 1; // 한번만 체크하는 변수. 딜러가 카드를 안받는다하면 다음부터는 카드를 받을 수 없음.
            continue;
        }

    }// 게임 무한루프 종료
}
```
블랙잭 게임의 메인이 되는 함수입니다.
주요기능은 다음과 같습니다.
1. 처음 카드 2장 드로우해서 판 세팅
2. 각 턴마다 플레이어와 딜러의 카드 드로우
3. 딜러는 알고리즘에 의해서 드로우를 결정함.

# choiceCard.c
```C
// 덱의 남은 카드리스트중 랜덤 숫자를 리턴 //
// start.c //
#include "start.h"

int choiceCard(){ // 덱의 남은카드를 매개변수로 받음
    int RandNum;
    while(1) {
        RandNum = rand() % SIZE; // 0 ~ 51까지의 난수 생성
        if(D.Check[RandNum] == 1) { // 해당 랜덤값의 카드가 플레이어/딜러에게 나눠지지 않았을 때만 나눠준다.
            D.Check[RandNum] = 0; // 나누어 줬으니 0으로 초기화
            return RandNum;
        }
    }
    printf("\n");
}
```
덱에 남은 카드리스트중에서 랜덤한 리스트를 리턴함.

# DealerCard.c
딜러가 카드를 드로우할지, 아니면 카드를 그만뽑을지를 정하는 알고리즘이 내장되어있는 소스.
알고리즘은 2-1의 알고리즘을 토대로 만들어 졌음.

# printgame.c
제목 그대로 게임화면을 출력해주는 소스

#start.h
이 프로그램의 뼈대를 담고있는 헤더파일.
각종 선언과 Struct 구조체변수 및 함수들이 내장되어있다.

***
<br><br><br>

