주의) 아직 연구중이기 때문에 틀린 내용을 기재할 수 있습니다.

         나모 웹에디터의 수식부분이 Version에 대해서 호환이 제대로 되지 않습니다.

         우선, 수정하긴 했지만 제대로 표현안된 부분이 있습니다.

 

Biped Walking Robot의 시작 - Project 기준

 전체적 모습 정하기

Degree of Freedom : 12개(발목에 두 개, 무릎에 한 개, 골반에 세 개, 오른쪽 왼쪽 합치면 12)

  다리의 길이 : 골반에서 무릎까지, 무릎에서 발목까지, 발 크기 등등

 무게 : 각각의 Link의 무게를 정한다.

 

 

 

 

 

 

 

 

좌표계 설정하기

 좌표계 설정은 중요하다

 Kinematics에 의해 정확한 위치를 계산하기 위해서 정확한 좌표계 설정이 필요하다

 좌표계 설정은 여러 가지 일 수가 있지만 다음 규칙은 지켜져야 한다.

     1. 회전축을 Z축으로 한다 (오옷~ Diablo의 Set Item 색깔이다)

      2. X축은 Z(I-1)축과 Z(I)축의 공통 법선으로 한다(Craig 방법에 따라 Index를 정했다)

      3. Y축은 오른손 법칙을 따라서 정한다

      4. Base 좌표계 [0]는 [1]과 Parameter가 가장 간단히 나오게 정하는 것이 좋다



 

  New 좌표계 설정이 나중에 따라오는 Kinematics, Dynamics, ZMP Dynamics등 모든 것에 영향을

 미치므로 대단히 신중히 고려하여 결정해야 한다.

 현재, 초기에 잡은 좌표계의 문제점으로 인해, 프로그램 작성 중 다음과 같은 문제점이 발견되었다.

  New  여러 가지 연구 끝에 좌표계를 확정했다.

           고정좌표계 [F]를 시작 위치에 두고, Base 좌표계 [B1]를 상체에 [B2]를 왼발, 오른발의 중간지점에 둔다.

          이동시켜야할 부분에 따라서 Kinematics는 [B1]을 기준으로 Top-down 방식으로 풀어야 하고,

         [B2]를 기준으로 Bottom-Up 방식으로도 풀어야 한다.

          Inverse Kinematics는 Analytic 방법을 쓴다.

 

Link Parameters Table 만들기

 두 Links의 관계를 표현하는 것중 널리 사용되는 방법은  Denavit-Hartenberg notation이다

 이 방법은 두 Links상의 관계를 4개의 Parameter를 사용하여 정의한다

 다음표는 우리 Project에 맞게 설정된 Table이다. Parameter 표시는 Craig 표시를 따랐다.

  참고) 괄호안은 Index, 각은 Degree로 표시

Link

    α(i-1)

a (i-1)

d (i)

Θ(i)

[1]

0

0

0

θ1(0)

[2]

-90

0

0

θ2(-90)

[3]

90

0

0

θ3(0)

[4]

0

L2

0

θ4(0)

[5]

0

L2

0

θ5(90)

[6]

-90

0

0

θ6(0)

    [표 1] Top Down Link Parameters Table

 

 Forward Kinematics

 Forward Kinematics는 주어진 Theta(Joint angle)에 대해서 End Effector의 위치 및 방향(Cartesian Space)를 구하는 식이다

 위에서 구한 Table을 가지고 Forward Kinematics를 구한다.

 [0]에서 [1]까지의 Transformation Matrix를 구하고 [1] 에서 [2]까지의 Trasformation Matrix를 구하고..

 [5]에서 [6]까지 구해서 모두를 Post-Multiplication 하여 [0]에서 [6]의 Trasformation Matrix를 구한다.

 [i-1]과 [I]의 Transformation Matrix는 다음 식에 의해서 구한다.

 

 

 Inverse Kinematics

 Inverse Kinematics는 주어진 End Effector의 위치 및 방향(Cartesian Space), 즉 [0]과 [6]의 Trasformation Matrix가 주어졌을 때

 Theta(Joint angle)를 구하는 식이다

  New Inverse 푸는 방법을 전에 소개했었는데, 본인도 제대로 이해가 되지 않은 상태로 잘못 올렸었다. 여기 참고 자료를 바탕으로 좀 자세히

 설명한다.

  Inverse Kinematics를 구하는 방법은  Analytical Solutions과 Numerical Solutions이 있다.

  Analytical Algorithm

   - 모든 해를 다 구할 수 있다. ==> Complete라고 불린다.

    - 여러 해중 원하는 해를 선택한다.

   - Numerical 방법 보다 계산 시간이 빠르다.

   - Numerical 방법 보다 reliable하다 ==> Error가 전혀 없다.

   - 다시 Closed-Form 과 Algebraic Elimination으로 나뉘어 진다.

      - Closed-Form 방법은 Closed-Form 수식의 집합으로서 직접적으로 해가 표현된다.

      - Closed-Form 방법은 특별한 경우나 6자유도 System에 대해서만 Closed-Form 해가 존재한다.

      - Algebraic Elimination 방법은 해가 Multivariable polynomial 식으로 나타난다.

   

  Numerical Algorithm

    - 모든 해를 구할 수 없고 오직 하나의 해에 대해서 수렴성을 판단하여 구한다.

    - Analytical 방법보다 계산 시간이 느리다.

    - Analytical 방법보다 reliable하지 못하다 ==> 수렴 오차가 있기 때문.

    - 이 방법의 장점은 System이 ill-posed인 경우에 사용된다. Analytical 방법은 ill-posed인 경우 해를 구할 수 없다.

    - 가장 흔한 세가지 방법

       1. Newton-Raphson Algorithm for solving systems of nonlinear equations

       2. Inverse Kinematics 문제를 Differential Equations으로 바꿔서 푸는 방법

       3. Inverse Kinematics를 nonlinear optimization 문제로 바꿔서 푸는 방법

  

 Parallel Mechanism VS Serial Mechanism

 Parallel Mechanism : Inverse Kinematics Solution은 한 개만 나온다. Forward Kinematics Solutions은 다수.

 Serial Mechanism : Inverse Kinematics Solutions은 다수, Forward Kinematics Solution은 한 개.

 

 Kinematics를 제대로 구했다면 End-Effector를 원하는 위치와 방향으로 이동시킬 수가 있게 된다.

 이제 Trajectory Plan을 하여 Robot을 움직여 보자. Jacobian과 관련하여 속도, 가속도, 각속도 관련 내용은 Trajectory다음에 다루기로 한다

 

 Trajectory

  Trajectory Plan을 하는 이유

   1. Actuators의 부하 최소화

   2. Biped Walking Robot의 경우 움직일 때 땅을 치지 않게 해야 함

   3. 원하는 Path로 이동 가능하게 함

   4. 하나의 System의 이동을 동시에 시작하여 동시에 끝나게 함.

   5. System의 허용 동작 속도 결정 

 

   Trajectory Scheme 크게 Joint Space와 Cartesian Space로 나뉜다.

 

  Joint Space Trajectory Scheme

   Trajectory Polynomial은 4-3-4, Five Cubic 등 여러 가지가 있으나 여기서는 가속도까지 Smooth하게 만들기 위해

  5차 Polynomial로 한다.

  알고 있는 것들 : 초기 angle, 각속도, 각가속도  끝 angle, 각속도, 각가속도  ==> 식이 6개 나오므로 5차 Polynomial을 만드는 것이 가능

  이제 매 Sampling Time마다 시간을 Polynomial에 대입하여 그 때의 Joint Angles을 구한다.

  이것을 나중에 Control Input으로 주게 된다. 이렇게 하면 우리가 설정한 Path를 따라서  End-Effector가 이동하게 된다.

  이 방법은 시작점과 끝나는 점을 알고 한번의 Inverse Kinematics만을 풀어서 Trajectory를 만들게 된다.

  이 방법은 Joint Level에서 Trajectory를 계획하므로 Robot이 움직일 때, 땅을 칠 수 있는 위험이 따르게 된다.

  즉, 우리가 계획한 Trajectory가 땅을 치는지 안치는지는 Cartesian Level로 확인을 해 봐야 한다.

 

 Cartesian Space Trajectory Scheme

이 계획법은 Robot의 움직이고자 하는 부분 (Base나 End-Effector)의 위치, 속도, 가속도 등을 가지고 위와 같이 5차 Polynomial을 만들 수 있다

이런 값들을 가지고 5차이하의 Polynomials을 만들고(X, Y, Z 3개)  매 Sampling Time마다 Sample Time을 구한 Polynomials에 대입하여

이동할 X,Y,Z의 위치를 알아낸다. 이 알아낸 (X,Y,Z)좌표를 가지고 Inverse Kinematics를 풀어서 Joint Angles을 구하게 되는 것이다.

이렇듯 Cartesian 계획법은 어떤 구간을 이동할 때, Sampling 시간마다 Inverse Kinematics를 구해야 하는 부담이 있다. 하지만 직진으로 이동하게

하거나 할 때는 이 방법을 사용해야만 한다.

우리는 이 방법을 사용하였는데, 그것은 설계한 Trajectory가 바닥을 차는 경우를 막기 위해서이다. 즉 발끝의 이동의 (X,Y,Z)의 궤적을 계획하여

매 sampling time마다 Inverse Kinematics를 풀어주게 된다. 5차 Cartesian Space의 polynomial을 설계했는데 X,Y,Z 세 축에 대해서 5차식을

세 개 만들어야 한다. 5차식을 구하려면 최소 6개의 식이 있어야 하는데, 따라서 각축별로 초기 (위치,속도, 가속도) 와 끝(위치,속도,가속도)를

안다고 가정하고 식을 구해야 한다.   를 각각 position x의 초기 (위치,속도, 가속도) 와 끝(위치,속도,가속도)라 하고,

 라 했을 때,  이 polynomial의 계수는 다음과 같은 일반식으로 얻을 수 있다. 는 끝나는 시간이다.





 

이렇게 5차식 정도까지로 궤적을 생성하는 것은 속도, 가속도, 충격(Jerk)까지 고려하여 어느 하나도 갑자기 변하는 것을 방지하기 위해서이다.

5차식이면, 속도 곡선은 4차식, 가속도는 3차식, Jerk는 2차식으로 나타나기 때문에, Jerk까지 각 곡선을 부드럽게 설계 할 수가 있다.

 

Velocity and Static Force

Linear Velocity

좌표계 [A]와 [B]가 있고, [B]좌표계에 어떤 Q가 있다고 할 때, Q의 Linear Velocity를 [A]에 대해 나타내면 다음과 같다.

다시 말해, Q가 선형적으로 움직일 때 Q의 속도를 [A]에 대해 표현하는 것이다.

 

즉, 여기서 Rotation Matrix R은 시간에 따라 변하지 않는다.

Rotational Velocity

Linear Velocity는 없고, [A]의 origin과 [B]의 origin이 같다는 가정하에

단지 좌표계 [A]와 [B]가 시간에 따라 Rotation Matrix R이 변할 때의 Q의 속도를 알아보자

일단, Q의 위치가 좌표계 [B]가 회전하더라도 [B]에 대해 상수로 표현된다면(일정하다면, 즉 좌표계 [B]에 붙어 있을 때)

[B]에 대한 Q의 속도는 0이 될 것이다. 하지만 [B]는 [A]에 대해 회전하므로 [A]에 대한 Q의 움직임에는 각속도가 존재하게 된다.



 

Velocity Propagation from link to link

Serial Mechanism의 robot은 links가 chain으로 연결되어 있는 형태이다. 따라서, 각 link의 속도(각속도,선속도)는

Base부터 시작하여 끝 link까지 순차적으로 계산할 수가 있다. "Propagation"이란 말은 현재의 link에서 다음 link로

속도가 전파된다는 의미이다. i+1번째의 link의 속도는 link i의 속도에 i+1 link 자체에서 생기는 속도 term이 더해진 형태로 나타난다.

link i+1의 각속도 = link i의 각속도 +  link i+1에 의한 회전 속도 로 나타낼 수 있다. 식으로 표현하면 다음과 같다.

                   

이 식은 link i를 기준으로 표현된 식임을 알 수 있다. 따라서 왼쪽 식에서, 양변에 rotation matrix 를 곱하면 다음과 같은 식을 얻는다.

                    (식1)

이제 link i+1의 선속도에 대해서 알아보자. link i+1의 origin의 선속도는 link i의 origin의 선속도와 link i의 회전 속도에 의해 나타나는 term으로 나타낸다.

이것을 식으로 나타내면 다음과 같다.

 양변에 을 곱하면,         (식2)

(식1)과 (식2)는 rotation joint의 경우에 해당하는 것이다. prismatic인 경우는 설명하지 않는다.

위 두식을 가지고 base로부터 차례 차례 다음 link로 선속도와 각속도를 구하면 끝단의 속도  를 구할 수 있다. base에 대해서의 속도를

알고 싶다면 위의 결과에 을 곱하면 된다. 즉 결과를 rotational matrix를 써서 base에 대해서 표현하면 되는 것이다.

 

 

Jacobian In Robotics

수학적으로 Jacobian의 개념에 대해서 알아보자.

서로 독립적인 6개의 변수(x)들로 이루어진 함수(y) 6개가 있다고 할 때, 그 관계가 다음과 같다고 가정하자.

                                

                                

                                

이것은 Vector개념으로 다음과 같이 표현할 수 있다.

                                                             Y = F(X)

이제 를 로 편미분 하면 다음과 같이 된다. 즉 gradient를 구하는 것과 같다.

                             

                             

                             

                             

                             

                             

이것은 다시 Vector개념으로 다음과 같이 표현된다.

                               

여기서 6x6 편미분 Matrix 를 Jacobian이라 한다. 그것을 J(X)로 표현한다. 또한 여기서 양변을 dt(미소 시간)으로 나누면 다음과 같다

                              

이것의 의미는 J(X)가 X의 미분값을 Y의 미분값으로 mapping한다는 것이다.여기서 J(X)는 Linear Transformation인 것을 알수 있다.

이제 이것이 Robotic에서 주로 어떤 경우에 쓰이는지 알아보자.

 1. Joint Space의 값(각속도, 각가속도)을 Cartesian 값으로 mapping 시킨다.

 2. Visual Servoing(Vision Data로 Robot을 제어하는 시스템)의 경우 Image 상의 Feature를 Robot의 Joint Value로 mapping

이렇듯 Jacobian은 수학적으로 미분의 multidimensional form의 Matrix이지 Robotics만을 위한 것이 아니다. Robotics에서는

필요에 맞게 이런 Jacobian을 사용하는 것이다. 여기서 주로 사용하는 것은 1번에 해당하는 것으로 다음과 같은 식이다.

                                                       

v는 Cartesian space상의 선속도이며 w는 Cartesian space상의 각속도이다.

이 식에서 알수 있듯이 Jacobian을 구하기 전에 Joint space, Cartesian space 에서의 각속도, 각가속도, 속도, 가속도에 대한 개념이 필요하다

Joint의 각속도 및 각가속도는 다음과 같이 구할 수 있다. 여기서 q는 Joint 의 각을 말한다. dt는 sampling time

 

 

Jacobian을 구하는 방법에는 몇 가지가 된다.

 1.Vector Cross Product Method

 2. Differential Translation and Rotation Method

 3. Strobing from the Newton-Euler Equations of Motion

여기서는 제일 간단하게 Jacobian을 구할 수 있는 Vector Cross Product Method만 소개한다.

Vector Cross Product Method

Base좌표계에 대하여 End-Effector의 선속도를 라 하고 각속도를 라 했을 때, 이 값은 다음과 같은 식으로 구한다.

   

Jacobian matrix의 개념이 잘 안와닿을 수 있기 때문에 이 Jabobian matrix의 column들의 physical 의미를 알아볼 필요가 있다.

각 columns의 값들은 해당 column의 joint만 회전 했을 때, joint 변화에 대한 End-effecot의 변화를 나타내는 것들이다.

예를 들어, (q)라는 것은 4번째 joint만 회전하고 나머지 joints는 모두 움직이지 않는다고 볼 때, End-effector의 변화를 나타내는

값을 가진다. 따라서, End-effector의 변화는 각각의 joint들이 회전하여 나타난 변화를 합친 것이 된다.

 





우리는 rotational joint만 사용하므로 J를 matrix form으로 쓰면 다음과 같다.



각 Joint의 회전 방향 z와 position vector P는 다음과 같이 구할 수 있다.

 

 

Static Forces

force와 moment도 velocity처럼 link to link로 propagation된다.

End-effector에 작용하는 force를 버티기 위해서는 얼마의 force와 torque가 각각의 joint에 가해져야 하는지 구하기 위해

End-effector에 작용하는 force를 포함하여 robot 전체를 하나의 static equilbrium으로 본다. 즉, End-effector의 force를 포함한

하나의 움직이지 않는 structure로 보고 각각의 joint의 force와 torque를 계산하게 된다. 여기서 말하는 End-effector에 미치는

force는 static force를 말한다. dynamic force는 고려하지 않는다.

우선, 몇 가지 정의를 한다.

 : link i-1에 의해서 link i에 발생된 force

 : link i-1에 의해서 link i에 발생된 torque

이 그림은 link i에 미치는 모든 force와 모든 moment를 나타낸 그림이다.

 link i번째의 양끝단에는 각각 좌표계 [i]와 [i+1]이 있고 각각  ,  , ,

이 있다. (기호가 그림과 다르더라도 이해 바람)는 좌표계 [i]에서 [i+1]까지의

위치 vector이다.

 

 

 

static equilbrium(정적 평행 가상 body)에서는 force의 합은 0이고, 어떤 점에서의 moment의 합도 0이 되는 가상 body이기 때문에

한 link에 작용하는 force와 moment의 합은 0이 된다. 따라서 다음과 같은 식을 얻을 수 있다.



 ( 가 빠진 이유는 moment의 작용점에 미치는 힘의 moment는 0이기 때문이다)

여기서 중요하게 생각될 수 있는 것은, force와 moment의 방향일 것인데, 위식을 보면 좌표계[i]에 미치는 것들은 '+'로

[i+1]에 미치는 것들은 '-'로 되어 있다. 부호는 어떤 기준을 정하여 일관되게 사용하면 된다.

위 식에서 같은 것을 보면 이것은 좌표계 [i+1]에 미치는 힘을 좌표계 [i]에 대해서 표현한 값이 되는데,

이런 것들을 모두 자기 좌표계(force나 moment가 미치는 좌표계)에 대해서 표현하여 정리하면 다음과 같다.



  (위의 식에서 )

이렇게 나타내는 이유는 반복식(iteration form)을 얻어내기 위한 것이다.

joint torque는 각 joint에 미치는 moment에 회전 방향의 성분이다. 따라서 다음과 같다.

  ( 는 joint의 회전 방향의 unit vector)

위 식을 가지면 End-effector에 특정 힘을 가했을 때, 각 joint에서 필요로 하는 torque가 얼마인지 simulation해 볼 수 있다.

 

Force와 Joint torque간의 관계

force와 Joint torque간의 관계를 energy 보존의 관점에서 살펴보자. energy 보존의 법칙이 성립한다고 가정하에 다음과 같이 쓴다.

 (dot product가 사용되었다)   ===>     (dot product의 정의에 의해)

여기서 Jacobian의 정의()의해 다음과 같은 결과를 얻는다.



이 식의 장점은 Cartesian Force를 Matrix의 inverse를 거치지 않고 Joint space의 Torque로 변활할 수 있다는 것이다.

 

 

Robot Dynamics

Dynamics는 로밧을 움직일 때 필요한 각 Joint의 Torque를 구하는데 필요하다. 즉, 특정 가속도, 속도로 움직이기 위해서 필요한

Joint torque를 계산한다. Robot의 Dynamics를 알기 위해서는 Kinematics, mass, Inertia등에 관한 지식을 알아야 한다.

 

Acceleration of a Rigid Body

앞에서는 Rigid body의 속도에 관한 것만 다루었다. 여기서는 Robot의 dynamics를 해석하기 위해서 가속도가 필요하게 된다.

Cartesian space의 선가속도는 식을 구해보자. 선속도와 회전 속도를 합친 속도는 앞에서 다음과 같이 구했다.

   이 식을 시간에 대해 미분하면 다음과 같다.



 이고,   이다. 이것을 위 식에 대입하면,



여기서, 일반적으로  Rigid body Robot의 경우는 Link의 무게 중심을 다루므로 Link 좌표계에 대해서 무게 중심의 속도는 변하지 않는다.

즉,  는 constant이고 따라서,  이 된다. 따라서 선가속도 식은 다음과 같이 정리된다.



여기서 주의깊게 볼 것은 선속도와 회전 속도가 합쳐진 속도를 미분해서 선가속도를 얻었다는 것이다.

착각할 수도 있겠는데, 선가속도는 link가 회전 운동 및 병진 운동에 의해서 나타나게 된다.

Angular Acceleration(각가속도)는 link가 어떤 축을 중심으로 회전할 때 생기는 각가속도를 의미하는 것이다.

 

Cartesian space의 각가속도(Angular Acceleration)식을 구해보자.

다음과 같은 상황에서의 각가속도를 구해보자.

[B]는 [A]에 대하여  의 각속도로 회전하고, [C]는 [B]에 대하여 의 각속도로 회전할 때, [A]에 대한 [C]의 각속도는 다음과 같다.

     이 식을 시간에 대해 미분하면 다음과 같다.

         여기서    이므로

각가속도 식은 다음과 같이 된다.



이식은 나중에 link의 angular acceleration을 계산할 때 사용된다.

 

Mass Distribution

일반적으로 자유도 1인 rigid body의 경우에는 mass라는 개념을 사용하지만, 한 축에 대해서 회전 운동이 있는 경우에는 mass라는 개념대신

Moment of Inertia(관성 모멘트)를 사용한다. Moment of Inetia는 나중에 Dynamics Equation을 세울 때 필요한 개념들이다.

제대로 알지 못하면 Dynamics Equation을 제대로 세울 수가 없게 된다.

어떤 물체의 moment of inertia를 일반화하여 matrix form으로 나타낸 것을 inertia tensor라 말한다.

좌표계 [A]에 대한 inertia tensor는 다음과 같다.







Inertia tensor를 다룰 때, inertia를 쉽게 구하기 위해서 parallel axis theorem이 사용된다.

inertia tensor는 같은 물체라도 어떤 좌표계를 기준으로 측정하느냐에 따라 그 값이 편한다.

여기서 중요하게 사용될 수 있는 것이 parallel axis theorem이다.

어떤 물체의 경우 Inertia tensor는 그 물체의 중심에 대해서 표현할 때 가장 간단하므로,

우선 물체 중심에 대한 inertia tensor를 구하고, 다음과 같은 parallel axis theorem을 사용하여 임의의 위치에 대한 inertia tensor를 구한다.

주의할 것은 parallel axis theorem은 inertia의 translation에 대해서만 적용되고 rotation에 대해서는 적용되지 않는다는 것이다.

       where   : [A]에 대한 moment of inertia,  : 무게 중심 [C]에 대한 moment of inertia

는 [A]에서 무게 중심까지 떨어진 위치를 나타낸다.

우리가 나중에 사용하게 될 Newton-Euler Dynamics에서는 Link의 무게 중심에서의 moment of inertia를 구하므로 다음과 같은

inertia tensor가 유용하게 쓰인다. 즉, 무게 중심에서의 inertia tensor는 다음과 같다.

     where (x,y,z)는 Link의 크기를 나타내는 폭,길이,높이이다.

 

 

Dynamics Equation

현재 Biped Walking 로밧에 사용되는  Dynamics는 크게 세 가지가 있다.

Newton-Euler방식, Lagrange-Euler방식, Generalized d'Alembert이다

  

 

Newton-Euler

Lagrange_Euler

Generalize d'Alembert

Multiplications

O(n)

O()

O()

Additions

O(n)

O()

O()

Kinematics Representation

Rotation, Position Matrices

4x4 Homogeneous Matrices

Rotation, Position Matrices

Equations of motion

Recursive Equations

Closed-form differential Equations

Closed-form differential Equations

기반

Force Balance

Energy

Energy

  

1.Newton-Euler

이 방법은 Recursive 방법으로서 어느 Plant건 간에 Inertial Tensors, Link Masses, Pc(각 Joint 좌표에서 그 Link의 무게 중심까지의 Vector)

, Link간의 Rotation Matrices를 알면 Joint Torque를 구할 수 있다. 이 방법은 Link들을 Outward(0->(n-1))로 Force와 Moment 평형을 기반으로

식을 전개해 나가고 다시 Inward(n~1)로 식을 전개하면서 각 Joint Torque를 구하게 된다. 공식 및 2축 Planar Manipulator 예제

Newton의 법칙은 다들 알 듯이 3개가 있다. 첫째가 관성의 법칙, 가속도의 법칙(?), 작용 반작용의 법칙이다.

여기서 사용할  equation은 2번째식으로서 다음과 같이 표현된다.



Euler's equation은 rigid body(강체)가 회전 각가속도를 가지고 회전운동을 할 때, 이 운동을 발생시키는 moment N과 관련된 식이다.



이제는 Robot이 특정 trajectory로 움직이기 위한 motors torques를 계산해야 한다.

먼저 우리가 미리 알고 있어야 할 정보가 어떤 것이 있는지 알아보자.

 1.Trajectory로부터 각 joint의 위치(angle),각속도,각가속도를 알아야 한다.

 2.Robot의 Kinematics (Link 길이, transformation matrix...)

 3.mass 관련(각 link의 mass 및 기준 좌표에서 각 mass까지의 위치 vector등..)

위와 같은 정보를 바탕으로 기준좌표로부터 양발의 끝단까지 순차적으로 Newton-Euler 식을 사용하여 각 좌표계의 force와 moment를

구하게 된다. 이렇게 해서 끝단까지 구했으면 이제는 역방향으로 끝단에서 기준좌표까지 순차적으로 joint torques를 구하게 된다.

 

Newon-Euler formulation

Outward interations i : 0 -> 5 (기준 좌표에서 발의 끝 좌표계까지 propagation)













 

Inward interations i : 6 -> 1







 

Motor 선정

본 내용은 "Robocon 중 보행 로봇의 기초 설계"를 바탕으로 한다.

여기서는 2족 보행 로밧에 대해서만 생각하기로 한다.

 

Torque

Robot이 움직일 때, 오른쪽 다리로지지하고, 왼쪽 다리를 이동할 때, 오른쪽 다리로 robot 전체의 무게를 지탱해야 한다.

일반적으로 n족 보행 로밧의 경우 각 다리가 지탱해야 할 무게는 전체 무게의 1/(n/2)만큼이고 각각의 다리의 지탱 무게를

합하면 robot 전체 무게의 2배가 된다. 즉, 2족의 경우는 한 다리가 전체 무게를 지탱해야 한다.

발목의 경우는 특히 큰 하중이 걸릴 수 있다. 발은지지한 상태에서 상체를 앞으로 숙이고자 할 때, 발목의 motor는

(전체 무게 x 발목에서 무게 중심까지의 거리) 만큼의 중력에 의한 moment를 견디어 내어야 한다. 원래 넘어지지 않게 torque를 가하려면

(전체 무게 x 발목에서 무게 중심까지의 거리) 만큼의 torque가 필요한데,

현실적으로는 (전체 무게 x 발목에서 발끝까지의 거리) 만큼의 torque를 견디어 내면 된다.

왜냐하면 그 이상의 torque를 가했을 때, 발끝이 들려 버리기 때문이다. 즉 앞으로 많이 숙이게 되면 넘어지게 되는 것이다. 즉 넘어질 만큼의

torque는 필요하지 않게 되는 것이다.

따라서 일반적으로 발목의 motor 선정은 (전체 무게 x 발목에서 발끝까지의 거리) 이상의 정격 torque를 낼 수 있는 것으로 하면 된다.

일반적으로 motor의 최대 torque보다 정격 torque가 훨씬 크다. 여기서 말하는 정격 torque라는 것은 수치로도 나와 있겠지만

그 의미는 motor를 정격 torque로 연속해서 가해 줘도 무리가 되지 않는 정도의 torque를 말한다.

아마 큰 torque를 motor가 감당하려면 필요 정격 torque가 상당히 큰 motor가 필요할 것이다. 하지만 일반적으로 motor의 빠른 속도를

이용하여 감속기로서 속도를 낮추는 대신 필요한 torque를 얻는다. 감속기라는 것은 gear들의 조합으로 gear box라도도 한다.

회전수와 torque사이에는 반비례 관계가 성립하므로 속도를 낮추는 대신 큰 torque를 얻을 수 있다.

예를 들어, 1/400 감속기를 사용한다고 했을 때, 모든 감속비가 그대로 torque를 증가 시키지는 못한다.그것은 내부 gear들의 마찰로 인한

손실이 발생하기 때문이다. 1/400의 감속기는 5단으로 되어 있다고 할 때, 효율을 계산하면 다음과 같다.

각 단의 효율을 90% 정도로 생각했을 때, 총 5단의 효율은 , 즉 59% 효율밖에 얻지 못한다. 따라서 실제 1/400 감속기를 사용하면

400 x 0.59 = 236. 즉 torque는 감속기를 달기 전보다 239배 만큼 증가하게 된다.

 

RPM(Revolution Per Minute)

2족 보행 로밧의 경우는 지지하는 발, 지지각과 움직이는 발, 유각에 속도가 이론상은 같으므로 어느 경우든 모든 motor의 정격 회전 속도 중

최대의 것을 선택하면 되겠다 . 감속기를 사용하고 있다면, 1/50 감속기, motor의 정격 회전 속도는 관절 속도의 50배 이상이어야 한다.

만약, 정격 torque가 1(kgf cm)이고 정격 회전속도가 6000rpm인 motor와 torque가 2(kgf cm)이고 3000rpm인 motor가 각각 있다면

정격 torque가 큰 놈을 선택하는게 좋다. 그 이유는 두 개의 정격 출력(정격 torque x 정격 회전수)는 같지만

첫번째 motor는 같은 torque를 얻기 위해서 더 감속비가 큰 것의 감속기를 달아야 하므로 내부 마찰에 의한 에너지 손실이 발생하게 되어

좋지 않다. 또, 회전수가 낮은 motor가 전기자의 관성의 영향이 작아서, 위치 결정 제어를 하는 경우 더 나은 응답성을 갖기 때문이다.

 

유격

gear를 조합할 때, gear가 매끈하게 돌아가게 하도록 유격을 주는 경우가 있는데, 이것은 motor가 회전할 때 덜컹거리게 할 수 있는

backlash를 유발한다. 보행 로밧의 경우 이 backlash는 치명적이다. 만약 발목에서 약 1도 정도의 backlash가 발생했다면,

약 150cm 정도 위의 상체에서는 150*0.0174 = 2.61 cm가 움직이게 된다. 이것은 예상 밖의 것으로서 오차가 된다. 여기에

발목 관절 뿐만 아니라 다른 관절에서도 backlash가 발생하면 더 크게 움직이고 오차도 커지게 된다. 이것은 충분히 전체 균형을

잃을 수 있게 할 정도이다. 따라서, 2족 보행 로밧에는 backlash가 작은 Harmonic drive나 ball 나사 구동, 유압 구동이 알맞다.

무조건 backlash가 없는 구동이 좋은 것이 아니다. wire 구동이나 timing belt 구동은 backlash는 작지만 강성(stiffness)이 낮기 때문에

진동이 발생할 수 있어서 좋지 않다.

 

무릎을 구부리는 이유

 현재 로밧의 걷는 동작은 먼저 발끝의 움직이는 방법을 정한후에 발목, 무릎, 허벅지 관절의 각도를 계산하여 그 계산대로 각도가 되도록

actuator를 움직이므로써 이루어진다. 발끝의 위치에서 각 관절의 각도를 구하는 계산을 Inverse Kinematics라고 한다. 무릎을 완전히

쭉 편 상태가 되면 Inverse Kinematics의 해를 구할 수 없는 경우가 발생한다. 즉, 다리를 쭉 편상태에서 앞의 어느 지점으로 이동하기 위한

Kinematics는 발끝이 그 지점까지 닿지 않으면 해가 존재하지 않게 되는 것이다. 이런 점을 singular point(특이점) 이란 한다.

무릎을 편 채 걷는 것이 근육에 부담이 된다는 것은 쉽게 알 수 있다. 사실 이족보행로밧은 특이점을 피하기 위해 무릎의 actuator가 계속해서

torque를 내야만 한다. 소위 편한 자세는 아니다.

 

충격을 완화시키는 Active Suspension

 보행 중의 착지 충격력은 로밧에게 여러 가지 악영향을 미친다. 발바닥의 쿠션재에 의해 갑자기 오는 격렬한 피크 충격력을 없앨 수는 있지만,

쿵하고 오는 큰 충격을 없앨 수는 없다.

 자동차나 차륜형 로밧은 타이어의 부드러움이외에 suspension 기구를 가지고 있어서 큰 충격을 완화시키고 있다.  통상의 spring과 damper

를 사용한 기구는 보행 로밧에 적합하지 않다. 왜냐하면 발을 들어올려 내딛으려고 하면 spring이 완전히 쭉 펴져서 발이 길어져 20cm를 들어

올리려고 했던 발이 10cm밖에 올라가지 않는 상황이 발생하게 된다. 따라서 계단을 오를 때에 특히 불히하다.

 따라서, 보행로밧에서는 spring과 damper를 사용하지 말고 actuator의 움직임으로 suspension의 역할을 만들어내는 active suspension을

사용하는 것이 좋다. active suspension을 실현하기 위해서는 실제로 발끝에 걸려 있는 힘을 sensor로 계측해야만 한다. 그리고 그 계측치가

목표치보다도 크면 발을 움츠리고 목표치보다 작으면 발을 뻗어 모터를 움직인다 .그러면 motor와 감속 gear를 사용한 다리라도 아마 일정한

압력의 air cylinder로 지탱하고 있는 것처럼 부드러운 발을 구현할 수 있다. 이것을 "힘 제어"라고 하며, 또한 발을 올리는 동작일 때에는 힘 제어를

중단하고 위치를 목표대로 하는 '위치 제어'로 하면 원하는 높이만큼 발을 올릴 수 있다.

그러나 여기에서 문제가 있다. 사실은 이 방법으로 로밧은 서 있을 수 없다. 발의 힘은 쭉 일정하기 때문에 로밧이 기울어져도 그것을 수정하여

균형을 맞출 수 있는 힘이 나오지 않는다. 즉, 상체가 기울어져도 발은 지면에 붙어 있으므로 계속 같은 힘을 내도록 되어 있기 때문이다.

따라서, active suspension의 제 2단계로서 아래 그림과 같이 가상적인 spring과 damper에 의해 마치 로밧의 동체가 공중에 지지되고 있는

것처럼 발의 힘을 제어한다. 이것을 'sky hook suspension'이라고 한다. 동체의 기울기는 gyro로 계측하고 만약 spring과 damper가 장착되어

있으면 어떠한 힘이 나오는지를 계산한다. 그 계산결과의 힘(회전력까지 포함)이 발의 힘으로 발생할 수 있도록 지지각의 힘 배분을 계산한다.

그리고 계산대로 다리를 힘 제어하면 된다. 이것으로 로밧이 요철지형이나 비탈면, 계단 등을 걸을 때에도 동체를 똑바로 유지할 수 있다.

또한, 지면이 부드러워서 발끝이 가라앉는 늪지, 논, 밭, 이불 위와 같은 곳도 비틀대지 않고 걸을 수 있다. 단, 가라앉는 발을 앞으로 내딛을

때에는 단단한 평지보다 더 높이 올려야만 한다. 이 sky hook suspension은 현재 4족과 6족 로봇에만 사용되고 있지만, 2족보행에서도

기본 원리는 같다.



로밧의 중심

 로밧은 중심이 높은 것이 좋을까 낮은 것이 좋을까?

 중심이 낮은 로밧은 세워두는 것이 간단하고 보행중에 그다지 신경쓰지 않아도 쓰러지지 않는다. 중심이 높으면 바닥에 약간 기복이 있거나

하는 사소한 조건에서도 쓰러지기 쉽기 대문에 항상 제어로 안정성을 확보해야만 한다. 그러나 중심이 높아  mechanism적으로 불안정한

로밧이 사실은 제어하기 쉽다. 바꾸어 표현하면 제어하기에 따라 재빨리 행동할 수 있는 것이다. 보행중에 갑자기 방향을 바꾼다든지 발을

딛는 장소를 갑자기 변경하는 등의 동작을 좀 더 빨리 할 수 있다. 반면에 중심이 낮은 로밧은 단순한 program으로 걸을 수 있지만, 기민한

진로 변경 등은 하기 어렵다.

 

정적 보행

 일찍이 2족 보행 로밧 개발 초기에는 다리나 동체의 운동을 느린 움직임으로 한정하고 있었다. 그러므로 예전의 로밧은 그렇게 천천히 걷고

있었던 것이다. 우선 양발로 똑바로 서 있다. 그리고 가령 오른발을 앞으로 내딛는 순서라면 우선 허리 부분을 왼쪽으로 기울이듯이 하여

체중 전체를 왼발로만 지탱할 수 있도록 한 후 오른발의 힘을 빼간다. 그리고 오른발을 천천히 바닥에서 떼어 위로 올린다. 그리고 오른발을

앞으로 내딛은 오른발의 양만큼 뒤쪽으로 끌어당긴 듯한 자세가 된다. 그리고 오른발을 살짝 지면에 착지시키고 당겼던 허리 자세를 원래대로

되돌려 간다. 그렇게 하면 왼발만으로 지탱되고 있던 체중이 착지한 오른발에도 걸리게 된다. 다시 허리를 오른쪽 앞으로 내밀어 가서 오른발에

체중 전체를 실은 후, 다음은 왼발을 들어올린다. 이렇게 살짝 살짝 발소리 안나게 살그머니 걷는 걸음걸이를 정적 보행이라 한다.

즉, 정적보행에는 힘의 효과가 없도록 천천히 걷는 것이다.

 왼쪽 그림같이 분산된 로밧도 그 중력의 중심은 가운데 위치하게 된다.

정적 보행에서는 균형을 유지하기 위해서는 무게중심의 위치를 지면에 projection 시킨 점이

다리가 접지하고 있는 점의 집합으로 만들어지는 영역의 내부에 있도록 하면 된다.

이것을 지지영역 또는 지지각 영역이라고 한다. 면적이 있는 지지각 영역을 만들기 위해서는

세 개 이상의 접지점이 필요하다. 로밧이 뒤꿈치, 발끝, 새끼발 이렇게 접하고 있다고도 생각할

수 있다. 세 점 이상이면 한 쪽 발만으로도 정적 안정적인 상태를 만들 수 있다.

 

즉, 정적 보행에서 오른발을 올릴 때는 허리를 왼쪽으로 기울여서 중심을 왼발 위로 가져가고, 계속해서 오른발을 앞으로 내밀 때에는 중심이 앞으로

많이 나와 왼발 위보다 튀어나오지 않도록 허리를 뒤쪽으로 당기고 있는 것이다. 오른발을 착지하고 양쪽 발로 서 있을 때에는 오른발과 왼발을

둘러싸는 듯한 큰  지지각 영역이 되기 때문에 중심을 왼발 위로부터 중앙을 지나 오른발 위로 이동하는 것이다. 정적 보행은 천천히 움직임으로써

로밧 kinematics만의 trajectory 계획만으로 안정적으로 걸을 수 있다는 것을 보여준다.

 

동적 보행

 물체가 움직일 때의 힘이라는 것은 보행에 어떠한 영향을 미치는 것일까? 좀 더 구체적으로 말하자면 로밧이나 인간의 몸의 각 부분이 가감속을

할 때의 효과이다. 물론 서있던 상태로부터 걷기 시작할 때에는 가속을 하고, 걷고 있는 상태로부터 정지할 때에는 감속을 하는 것인데, 이것은

로밧 전체의 가감속으로, 사실 그 가감속 효과는 그다지 효과가 없다. 가감속의 크기가 작은 것이다. 그것보다도 발을 흔들거나 팔을 흔드거나

동체를 움직이거나 하는 것의 효과가 더 크다. 일예로 머리의 가속도가 로밧의 균형에 어떠한 영향을 주는지를 생각한다. 결론을 미리 말하자면

머리의 가속도 때문에 동체로부터 머리에 전돨되고 있는 힘이 효과가 있는 것이다. 질량이 있는 물체를 가속할 때에는 외부로부터 힘을 가해야 한다.

머리를 앞뒤로 가속할 때에는 머리에 전후방향의 힘을 가하게 된다.

왼쪽 그림과 같이 머리는 질량 m의 질량점이라고 하자. 또한 머리를 지탱하는 목 부분으 구조는 인간과 달리

동체 위에 rail이 장착되어 있고, 그 위를 미끄러지는 도르래가 있으며 거기에 머리가 장착되어 있다고 하자.

머리를 가속도 a로 앞쪽을 향해 가속할  때에는 Newton의 운동 제2 법칙(F=ma)에 의하면 ma의 힘이 필요하다.

motor가 힘을 내서 머리를 앞으로 가속하기 위해 앞쪽을 향한 힘을 내었을 때에는 그 반동으로 동체가 뒤쪽으로

향해 ma의 힘을 받고 있다. 이 반작용의 힘 때문에 머리를 앞으로 가속할 때에는 동체가 뒤쪽을 향한 힘을 받고,

반대로 머리를 뒤쪽으로 가속할 때에는 동체가 앞쪽을 향한 힘을 받는다.

로밧이 앞으로 쓰러질 것 같이 되면 발끝에 힘을 집중시키고, 뒤쪽으로 쓰러질 것 같으면 뒤꿈치로 체중을 지탱하도록 하면 된다. 이 체중을 지탱하는 힘의

중심, 즉 발바닥이 바닥으로부터 받고 있는 힘의 중심을 이동시키면 된다. 발바닥이 바닥으로부터 받고 있는 힘의 중심을 "상반력 중심점" 이라고 한다.

왼쪽 그림과 같이 발바닥 전체에 걸려 있는 힘을 합계한 중심과 같은 것이 상반력 중심점이다.

이 상반력 중심점은 "Zero Moment Point" 라고 불리는 경우가 많다.

참고적으로, ZMP라는 말은 로밧 공학자들 사이에서도 확정적이지는 않지만, sensor로 측정하는

등의 방법으로 측정한 실제로 바닥으로부터 받고 있는 힘의 중심을 가리켜 "상반력 중심점" 또는

"(진정한) Zero Moment Point)라 하며, 이후에 설명하는 것과 같은 계산에 의해 산출하는 가상적인

힘의 중심을 "(계획상의) Zero Moment Point"라고 부르기도 한다.

로밧이 정지하고 있어서 가감속 운동을 전혀 하지 않을 때에는 ZMP와 중심의 바닥면에의 투영점이

일치한다. 왼쪽 그림에서 첫 번째 것은 정적 균형이 맞아 쓰러지지 않고, 두 번째 그림은 정적 균형이

맞지 않아 앞으로 쓰러지게 된다.

머리에만 질량이 있는 로밧에 가속이 있는 경우를 생각해 보자. 머리를 앞쪽으로 가속도 a로 가속시키기

위해 동체로부터 머리에 ma로 왼쪽방향의 힘을 전달한다. 그 반작용으로 동체를 머리로부터 ma의 오른쪽

방향의 힘을 받는다. 그밖에 머리의 중량을 지탱하는 힘의 반작용으로서 mg의 아래 방향의 힘이 걸린다.

그 다음은 바닥으로부터의 힘 N이 걸린다. 이 3개의 힘의 합계가 평행이동의 힘으로서도 회전의 힘으로서도

 모두 zero 라는 것이 로밧의 균형이 취해져 있다는 것이다. 왼쪽 그림과 같이 3개의 힘의 합계가 zero이기

위해서는 힘 vector를 연결하여 만들어지는 삼각형이 닫혀 있으면 된다. 여기서 머리의 중량과 가속도는 미리

정해진 것이므로 mg와 ma는 달라지지 않는다. 그렇게 되면 바닥으로부터의 힘 N를 삼각형이 닫히도록

하면 된다. 즉 그림처럼 Q점에 바닥으로부터의 힘 N이 걸리면 되는 것이다. 이 Q점을 "계획상의 ZMP" 라고 한다.

굳이 "계획상의" 라고 하는 것은 계획한 운동을 실행하기 위해서는 이 점에 ZMP가 있는 것이 희망이라는 의미이다.

현실의 ZMP가 Q점이 되는지 않되는지 이 Q점에 실제로 발이 있는지 아닌지에 따라 다르다. 만약 발끝이 점 접지라면

Q점에 딱 맞는 위치에 발끝이 있어야 한다. 발바닥의 면적이 있는 경우에는 그 발바닥의 범위 내에 Q점이 포함되어

있으면 된다. 이렇게 계획상의 원하는 ZMP의 위치에 현실적인 발이 있는지 그렇지 않은지 점검하는 것이 "동적 균형 검사"이다. 위 예로 든 그림에서는 Q점에

발이 없기 때문에 현실적인 ZMP는 Q점에 존재할 수 없다. 즉, 동적 균형 검사에서 불합격이며, 이 그림과 같은 머리의 가속도 a는 실현할 수 없는 것을 나타낸다.

따라서, 계획상의 ZMP를 좀 더 앞으로 하여 발바닥의 범위 내에 넣기 위해서는 가속도 a를 좀 더 작게 해야 한다.

중력만을 생각하는 정적 균형 검사와 비교해보면, 정적 균형 검사는 중심의 바닥면에의 투영점이 발의 접지점을 둘러싼 다각형인 지지각  영역 내에 있으면 되는

것이고, 한편 동적 균형 검사는 계획상의 ZMP인 Q점이 지지각  영역 내에 있으면 된다는 것이다. 이 둘의 차이는 중심 투영점이 ZMP로 바뀐 것 뿐이다.

따라서, ZMP를 동적 중심이라고 생각하기도 한다. 아울러 동적 균형 검사를 하는 경우에는 이미 정적 균형 검사는 할 필요가 없다. 즉, ZMP가 지지각  영역 내에

있으면 중심 투영점은 지지각 영역의 외부에 있어도 된다.