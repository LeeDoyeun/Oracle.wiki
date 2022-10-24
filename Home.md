Select 문 사용하기.

-> select 컬럼선택 from 테이블선택

 컬럼 선택에는 모든 컬럼을 검색하고 싶다면 *을, 특정 컬럼명 여러개을 출력하고 싶다면 컬럼명을,로 구분하여 여러개 기술하면 된다.

----------------------------------------------------------------------------------------------------------------------------

--회사와 관련된 모든 나라 정보를 출력해 보자.

select * from countries;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

CO COUNTRY_NAME                              REGION_ID

-- ---------------------------------------- ----------

AR Argentina                                         2

AU Australia                                         3

BE Belgium                                           1

BR Brazil                                            2

CA Canada                                            2

CH Switzerland                                       1

CN China                                             3

DE Germany                                           1

DK Denmark                                           1

EG Egypt                                             4

FR France                                            1

​

CO COUNTRY_NAME                              REGION_ID

-- ---------------------------------------- ----------

IL Israel                                            4

IN India                                             3

IT Italy                                             1

JP Japan                                             3

KW Kuwait                                            4

ML Malaysia                                          3

MX Mexico                                            2

NG Nigeria                                           4

NL Netherlands                                       1

SG Singapore                                         3

UK United Kingdom                                    1

​

CO COUNTRY_NAME                              REGION_ID

-- ---------------------------------------- ----------

US United States of America                          2

ZM Zambia                                            4

ZW Zimbabwe                                          4

​

25개 행이 선택되었습니다. 

------------------------------------------------------------------------------------------------------------------

--회사와 관련있는 대륙 정보를 모두 출력해보자.

select * from regions;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

 REGION_ID REGION_NAME              

---------- -------------------------

         1 Europe                   

         2 Americas                 

         3 Asia                     

         4 Middle East and Africa   

​

--회사와 관련있는 부서가 존재하는 모든 지역정보를 출력해 보자.

select * from locations;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

LOCATION_ID STREET_ADDRESS               POSTAL_CODE  CITY               STATE_PROVINCE            CO

----------- ---------------------------------------- ------------ ------------------------------ ------------------------- --

       1000 1297 Via Cola di Rie                     00989        Roma                                                     IT

       1100 93091 Calle della Testa                  10934        Venice                                                   IT

       1200 2017 Shinjuku-ku                         1689         Tokyo                          Tokyo Prefecture          JP

       1300 9450 Kamiya-cho                          6823         Hiroshima                                                JP

       1400 2014 Jabberwocky Rd                      26192        Southlake                      Texas                     US

       1500 2011 Interiors Blvd                      99236        South San Francisco            California                US

       1600 2007 Zagora St                           50090        South Brunswick                New Jersey                US

       1700 2004 Charade Rd                          98199        Seattle                        Washington                US

       1800 147 Spadina Ave                          M5V 2L7      Toronto                        Ontario                   CA

       1900 6092 Boxwood St                          YSW 9T2      Whitehorse                     Yukon                     CA

       2000 40-5-12 Laogianggen                      190518       Beijing                                                  CN

​

LOCATION_ID STREET_ADDRESS               POSTAL_CODE  CITY               STATE_PROVINCE            CO

----------- ---------------------------------------- ------------ ------------------------------ ------------------------- --

       2100 1298 Vileparle (E)                       490231       Bombay                         Maharashtra               IN

       2200 12-98 Victoria Street                    2901         Sydney                         New South Wales           AU

       2300 198 Clementi North                       540198       Singapore                                                SG

       2400 8204 Arthur St                                        London                                                   UK

       2500 Magdalen Centre, The Oxford Science Park OX9 9ZB      Oxford             Oxford                    UK

       2600 9702 Chester Road                        09629850293  Stretford                  Manchester                UK

       2700 Schwanthalerstr. 7031                    80925        Munich                         Bavaria                   DE

       2800 Rua Frei Caneca 1360                     01307-002    Sao Paulo                      Sao Paulo                 BR

       2900 20 Rue des Corps-Saints                  1730         Geneva                         Geneve                    CH

       3000 Murtenstrasse 921                        3095         Bern                           BE                        CH

       3100 Pieter Breughelstraat 837                3029SK       Utrecht                        Utrecht                   NL

​

LOCATION_ID STREET_ADDRESS               POSTAL_CODE  CITY               STATE_PROVINCE            CO

----------- ---------------------------------------- ------------ ------------------------------ ------------------------- --

       3200 Mariano Escobedo 9991                    11932        Mexico City               Distrito Federal,         MX

​

23개 행이 선택되었습니다. 

====================================================================

하나의 컬럼을 출력하고 싶다면 컬럼 선택 부분에 하나의 컬럼명을 기술 하면 된다.

----------------------------------------------------------------------------------------------------------------------------

--회사관련 건물들의 거리 주소만 출력해 보자.

select street_address from locations;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

STREET_ADDRESS                          

----------------------------------------

1297 Via Cola di Rie

93091 Calle della Testa

2017 Shinjuku-ku

9450 Kamiya-cho

2014 Jabberwocky Rd

2011 Interiors Blvd

2007 Zagora St

2004 Charade Rd

147 Spadina Ave

6092 Boxwood St

40-5-12 Laogianggen

​

STREET_ADDRESS                          

----------------------------------------

1298 Vileparle (E)

12-98 Victoria Street

198 Clementi North

8204 Arthur St

Magdalen Centre, The Oxford Science Park

9702 Chester Road

Schwanthalerstr. 7031

Rua Frei Caneca 1360 

20 Rue des Corps-Saints

Murtenstrasse 921

Pieter Breughelstraat 837

​

STREET_ADDRESS                          

----------------------------------------

Mariano Escobedo 9991

​

23개 행이 선택되었습니다. 

----------------------------------------------------------------------------------------------------------------------------

--회사에 존재하는 모든 작업 아이디만 출력해보자.

select job_id from jobs;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

JOB_ID    

----------

AC_ACCOUNT

AC_MGR

AD_ASST

AD_PRES

AD_VP

FI_ACCOUNT

FI_MGR

HR_REP

IT_PROG

MK_MAN

MK_REP

​

JOB_ID    

----------

PR_REP

PU_CLERK

PU_MAN

SA_MAN

SA_REP

SH_CLERK

ST_CLERK

ST_MAN

​

19개 행이 선택되었습니다.

----------------------------------------------------------------------------------------------------------------------------

--회사에 존재하는 모든 (직업)직무에 이름을 출력해보자.

select job_title from jobs;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

JOB_TITLE                          

-----------------------------------

President

Administration Vice President

Administration Assistant

Finance Manager

Accountant

Accounting Manager

Public Accountant

Sales Manager

Sales Representative

Purchasing Manager

Purchasing Clerk

​

JOB_TITLE                          

-----------------------------------

Stock Manager

Stock Clerk

Shipping Clerk

Programmer

Marketing Manager

Marketing Representative

Human Resources Representative

Public Relations Representative

​

19개 행이 선택되었습니다. 

===================================================================

여러개의 컬럼을 출력하고 싶다면 컬럼 선택 부분에 ,를 이용하여 여러개 기술 하면 된다. 

----------------------------------------------------------------------------------------------------------------------------

--모든 사원의 이름과 성을 출력해 보자.

select first_name,last_name from employees;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Ellen                Abel                     

Sundar               Ande                     

Mozhe                Atkinson                 

David                Austin                   

Hermann              Baer                     

Shelli               Baida                    

Amit                 Banda                    

Elizabeth            Bates                    

Sarah                Bell                     

David                Bernstein                

Laura                Bissot                   

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Harrison             Bloom                    

Alexis               Bull                     

Anthony              Cabrio                   

Gerald               Cambrault                

Nanette              Cambrault                

John                 Chen                     

Kelly                Chung                    

Karen                Colmenares               

Curtis               Davies                   

Lex                  De Haan                  

Julia                Dellinger                

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Jennifer             Dilly                    

Louise               Doran                    

Bruce                Ernst                    

Alberto              Errazuriz                

Britney              Everett                  

Daniel               Faviet                   

Pat                  Fay                      

Kevin                Feeney                   

Jean                 Fleaur                   

Tayler               Fox                      

Adam                 Fripp                    

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Timothy              Gates                    

Ki                   Gee                      

Girard               Geoni                    

William              Gietz                    

Douglas              Grant                    

Kimberely            Grant                    

Nancy                Greenberg                

Danielle             Greene                   

Peter                Hall                     

Michael              Hartstein                

Shelley              Higgins                  

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Guy                  Himuro                   

Alexander            Hunold                   

Alyssa               Hutton                   

Charles              Johnson                  

Vance                Jones                    

Payam                Kaufling                 

Alexander            Khoo                     

Janette              King                     

Steven               King                     

Neena                Kochhar                  

Sundita              Kumar                    

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Renske               Ladwig                   

James                Landry                   

David                Lee                      

Jack                 Livingston               

Diana                Lorentz                  

Jason                Mallin                   

Steven               Markle                   

James                Marlow                   

Mattea               Marvins                  

Randall              Matos                    

Susan                Mavris                   

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Samuel               McCain                   

Allan                McEwen                   

Irene                Mikkilineni              

Kevin                Mourgos                  

Julia                Nayer                    

Donald               OConnell                 

Christopher          Olsen                    

TJ                   Olson                    

Lisa                 Ozer                     

Karen                Partners                 

Valli                Pataballa                

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Joshua               Patel                    

Randall              Perkins                  

Hazel                Philtanker               

Luis                 Popp                     

Trenna               Rajs                     

Den                  Raphaely                 

Michael              Rogers                   

John                 Russell                  

Nandita              Sarchand                 

Ismael               Sciarra                  

John                 Seo                      

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Sarath               Sewall                   

Lindsey              Smith                    

William              Smith                    

Stephen              Stiles                   

Martha               Sullivan                 

Patrick              Sully                    

Jonathon             Taylor                   

Winston              Taylor                   

Sigal                Tobias                   

Peter                Tucker                   

Oliver               Tuvault                  

​

FIRST_NAME           LAST_NAME                

-------------------- -------------------------

Jose Manuel          Urman                    

Peter                Vargas                   

Clara                Vishney                  

Shanta               Vollman                  

Alana                Walsh                    

Matthew              Weiss                    

Jennifer             Whalen                   

Eleni                Zlotkey                  

​

107개 행이 선택되었습니다. 

----------------------------------------------------------------------------------------------------------------------------

--사원의 사번과 이메일을 출력해 보자.

select employee_id,email from employees;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        100 SKING                    

        101 NKOCHHAR                 

        102 LDEHAAN                  

        103 AHUNOLD                  

        104 BERNST                   

        105 DAUSTIN                  

        106 VPATABAL                 

        107 DLORENTZ                 

        108 NGREENBE                 

        109 DFAVIET                  

        110 JCHEN                    

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        111 ISCIARRA                 

        112 JMURMAN                  

        113 LPOPP                    

        114 DRAPHEAL                 

        115 AKHOO                    

        116 SBAIDA                   

        117 STOBIAS                  

        118 GHIMURO                  

        119 KCOLMENA                 

        120 MWEISS                   

        121 AFRIPP                   

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        122 PKAUFLIN                 

        123 SVOLLMAN                 

        124 KMOURGOS                 

        125 JNAYER                   

        126 IMIKKILI                 

        127 JLANDRY                  

        128 SMARKLE                  

        129 LBISSOT                  

        130 MATKINSO                 

        131 JAMRLOW                  

        132 TJOLSON                  

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        133 JMALLIN                  

        134 MROGERS                  

        135 KGEE                     

        136 HPHILTAN                 

        137 RLADWIG                  

        138 SSTILES                  

        139 JSEO                     

        140 JPATEL                   

        141 TRAJS                    

        142 CDAVIES                  

        143 RMATOS                   

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        144 PVARGAS                  

        145 JRUSSEL                  

        146 KPARTNER                 

        147 AERRAZUR                 

        148 GCAMBRAU                 

        149 EZLOTKEY                 

        150 PTUCKER                  

        151 DBERNSTE                 

        152 PHALL                    

        153 COLSEN                   

        154 NCAMBRAU                 

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        155 OTUVAULT                 

        156 JKING                    

        157 PSULLY                   

        158 AMCEWEN                  

        159 LSMITH                   

        160 LDORAN                   

        161 SSEWALL                  

        162 CVISHNEY                 

        163 DGREENE                  

        164 MMARVINS                 

        165 DLEE                     

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        166 SANDE                    

        167 ABANDA                   

        168 LOZER                    

        169 HBLOOM                   

        170 TFOX                     

        171 WSMITH                   

        172 EBATES                   

        173 SKUMAR                   

        174 EABEL                    

        175 AHUTTON                  

        176 JTAYLOR                  

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        177 JLIVINGS                 

        178 KGRANT                   

        179 CJOHNSON                 

        180 WTAYLOR                  

        181 JFLEAUR                  

        182 MSULLIVA                 

        183 GGEONI                   

        184 NSARCHAN                 

        185 ABULL                    

        186 JDELLING                 

        187 ACABRIO                  

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        188 KCHUNG                   

        189 JDILLY                   

        190 TGATES                   

        191 RPERKINS                 

        192 SBELL                    

        193 BEVERETT                 

        194 SMCCAIN                  

        195 VJONES                   

        196 AWALSH                   

        197 KFEENEY                  

        198 DOCONNEL                 

​

EMPLOYEE_ID EMAIL                    

----------- -------------------------

        199 DGRANT                   

        200 JWHALEN                  

        201 MHARTSTE                 

        202 PFAY                     

        203 SMAVRIS                  

        204 HBAER                    

        205 SHIGGINS                 

        206 WGIETZ                   

​

107개 행이 선택되었습니다. 

----------------------------------------------------------------------------------------------------------------------------

--직업 이력에 있는 사원들의 사번, 직업시작일, 직업종료일을 출력해 보자.

select employee_id, start_date, end_date from job_history;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

EMPLOYEE_ID START_DA END_DATE

----------- -------- --------

        102 01/01/13 06/07/24

        101 97/09/21 01/10/27

        101 01/10/28 05/03/15

        201 04/02/17 07/12/19

        114 06/03/24 07/12/31

        122 07/01/01 07/12/31

        200 95/09/17 01/06/17

        176 06/03/24 06/12/31

        176 07/01/01 07/12/31

        200 02/07/01 06/12/31

​

10개 행이 선택되었습니다. 

----------------------------------------------------------------------------------------------------------------------------

-- 직업별 직업명,최소,최대 급여를 출력해 보자.

select job_title, min_salary ,max_salary from jobs;

----------------------------------------------------------------------------------------------------------------------------

아래와 같이 출력된다.

​

JOB_TITLE                           MIN_SALARY MAX_SALARY

----------------------------------- ---------- ----------

President                                20080      40000

Administration Vice President            15000      30000

Administration Assistant                  3000       6000

Finance Manager                           8200      16000

Accountant                                4200       9000

Accounting Manager                        8200      16000

Public Accountant                         4200       9000

Sales Manager                            10000      20080

Sales Representative                      6000      12008

Purchasing Manager                        8000      15000

Purchasing Clerk                          2500       5500

​

JOB_TITLE                           MIN_SALARY MAX_SALARY

----------------------------------- ---------- ----------

Stock Manager                             5500       8500

Stock Clerk                               2008       5000

Shipping Clerk                            2500       5500

Programmer                                4000      10000

Marketing Manager                         9000      15000

Marketing Representative                  4000       9000

Human Resources Representative            4000       9000

Public Relations Representative           4500      10500

​

19개 행이 선택되었습니다. 

​

distinct로 중복제거하기

이전 sql문들은 중복 데이터가 있으면 여러개 출력이 된다. 중복 데이터를 없애고 싶으면 distinct를 사용하면 된다.

​

select distinct employee_id from job_history; --7개가 출력 된다.

EMPLOYEE_ID

-----------

        101

        102

        114

        122

        176

        200

        201

​

7개 행이 선택되었습니다. 

--------------------------------------------------------------------------------------------------

select employee_id from job_history; --10개가 출력 된다.

EMPLOYEE_ID

-----------

        101

        101

        102

        114

        122

        176

        176

        200

        200

        201

​

10개 행이 선택되었습니다. 

---------------------------------------------------------------------------------------------------

select * from job_history; --10개가 출력 된다.

EMPLOYEE_ID START_DA END_DATE JOB_ID     DEPARTMENT_ID

----------- -------- -------- ---------- -------------

        102 01/01/13 06/07/24 IT_PROG               60

        101 97/09/21 01/10/27 AC_ACCOUNT           110

        101 01/10/28 05/03/15 AC_MGR               110

        201 04/02/17 07/12/19 MK_REP                20

        114 06/03/24 07/12/31 ST_CLERK              50

        122 07/01/01 07/12/31 ST_CLERK              50

        200 95/09/17 01/06/17 AD_ASST               90

        176 06/03/24 06/12/31 SA_REP                80

        176 07/01/01 07/12/31 SA_MAN                80

        200 02/07/01 06/12/31 AC_ACCOUNT            90

​

10개 행이 선택되었습니다. 

select distinct * from job_history; --10개가 출력 된다.

----------------------------------------------------------------------------------------------------

EMPLOYEE_ID START_DA END_DATE JOB_ID     DEPARTMENT_ID

----------- -------- -------- ---------- -------------

        102 01/01/13 06/07/24 IT_PROG               60

        101 97/09/21 01/10/27 AC_ACCOUNT           110

        101 01/10/28 05/03/15 AC_MGR               110

        201 04/02/17 07/12/19 MK_REP                20

        114 06/03/24 07/12/31 ST_CLERK              50

        122 07/01/01 07/12/31 ST_CLERK              50

        200 95/09/17 01/06/17 AD_ASST               90

        176 06/03/24 06/12/31 SA_REP                80

        176 07/01/01 07/12/31 SA_MAN                80

        200 02/07/01 06/12/31 AC_ACCOUNT            90

​

10개 행이 선택되었습니다. 

===>distinct는 출력된 모든 컬럼 값이 동일할 때 하나만 출력 된다. 일부분만 동일 하면 모두 다 출력이 된다. 따라서, 모든 컬럼의 값이 동일한 데이터가 없으므로 10개의 데이터 모두가 출력 되었다.

​

select distinct employee_id,department_id from job_history; --7개가 출력 된다.

EMPLOYEE_ID DEPARTMENT_ID

----------- -------------

        176            80

        101           110

        200            90

        102            60

        114            50

        201            20

        122            50

​

7개 행이 선택되었습니다. 

==>해당 테이블의 총 데이터 개수가 10개이므로 employee_id,department_id 컬럼의 출력값에 중복되는 데이터가 3개 존재한다는 의미다.

​

select의 where절

select 컬럼선택 from 테이블선택 where 조건선택

 지금까지 sql문은 테이블에 있는 모든 데이터(row)가 출력 되었다. where절에 비교 연산자를 사용한 조건문을 작성하여 해당 조건에 맞는 데이터만 출력 할 수 있다.

 예를 들면 테이블에 나이를 저장하는 age 컬럼명이 있고 age가 50이상인 데이터만 출력하고 싶다면 where절에 where age>50 이라고 입력 하여 전체 데이터중 age가 50보다 큰 데이터만 출력할 수있다. 문자의 비교는 사전순으로 먼저나온 문자가 작고, 나중에 나온 문자가 크다. 시간은 과거의 시간보다 현재의 시간이 크고 현재 시간보다 미래 시간이 크다. 


--봉급이 10000이상인 사원의 아이디와 이름과 봉급을 출력하는 구문은 다음과 같다.

select employee_id, first_name, salary from employees where salary>=10000; 

​

--부서번호가 50인 사원 정보를 출력하는 구문은 다음과 같다. 

 select * from employees where department_id=50;

​

--직업 아이디가 'AC_MGR'인 직업정보를 출력하는 구문은 다음과 같다. 

select * from jobs where job_id='AC_MGR';

 –'ac_mgr'로 입력하면 아무것도 출력되지 않는것을 확인할 수 있다. 데이터는 대소문자를 구분한다.

​

 --작업아이디가 'FI_ACCOUNT'이 아닌 작업아이디 정보을 출력하는 구문은 다음과 같다.

 select * from jobs where job_id != 'FI_ACCOUNT';

​

 --2003년 9월 17일 이후에 입사한 사원의 사번,고용일, 전화번호를 출력하는 구문은 다음과 같다.

select * from employees where hire_date> '2003-09-17';--1번

select * from employees where hire_date> to_date('2003:09:17 00:00:00', 'YYYY:MM:DD HH24:MI:SS');--2번

​

null 검색하기

특정 컬럼에 null이 들어 있는 데이터를 찾을때 = 연산자를 사용해서 찾을 수 없다. 

특정 컬럼에 null이 들어 있는 데이터를 찾고 싶다면 ‘where 컬럼명 is null’ 

null이 아닌 데이터를 찾고 싶다면 ‘where 컬럼명 is not null’를 사용하면 된다.

​

--관리자가 없는 사원의 정보를 출력하고 싶을 때,

 select * from employees where manager_id=null; --이렇게 코드를 작성하면 동작하지 않는다.

아래와 같이 작성해야한다.

select * from employees where manager_id is null; -- null인경우 선택

select * from employees where manager_id is not null; -- null이 아닌경우 선택

--커미션이 있는 사원의 정보를 출력하는 구문은 다음과 같다.

select * from employees where commission_pct is not null; 

--부서를 배정받지 못한 사원을 출력하는 구문은 다음과 같다.

select * from employees where department_id is null; 

--커미션이 있는 사원중 봉급이 10000이상인 사원의 정보를 출력하는 구문은 다음과 같다.

select * from employees where commission_pct is not null and salary>=10000;

​

컬럼 연산

컬럼을 연산자로 연산하여 새로운 결과를 얻어낼 수 있다. <컬럼+컬럼>, <컬럼+숫자>, <숫자+숫자>

​

--사원의 봉급을 50증가한 형태로 출력하는 구문은 다음과 같다.

select salary,salary+50 from employees;

--사원의 현봉급보다 10%증가한 형태로 출력하는 구문은 다음과 같다.

select salary,salary*1.1 from employees;

--사원의 현봉급보다 2배증가한 형태로 출력하는 구문은 다음과 같다.

select salary, salary+salary, salary*2 from employees;

​

컬럼 별명 as

연산된 컬럼명은 복잡 해서 별명을 이용해서 컬럼명을 변경 해야 사용하기 쉽다. 

‘select 컬럼명 as 별명’ 일반 컬럼 명이나 연산된 컬럼명 다음에 as를 이용해서 별명을 기술 할 수 있다. 

여기서 as를 생략할 수 있다. 

​

--사원의 봉급을 50증가한 형태로 컬럼명을 upgradeSalary로 출력하는 구문은 다음과 같다.

 select salary,salary+50 as upgradeSalary from employees;

 select salary,salary+50 upgradeSalary from employees;--as 생략한 구문, 결과는 동일하다.

 --사원의 현봉급 보다 10%증가한 형태로 컬럼명을 upgradeSalary로 출력하는 구문은 다음과 같다.

 select salary,salary*1.1 as upgradeSalary from employees;

​

Concatenation(||)를 이용한 컬럼 합치기 

Concatenation(||)를 사용하여 컬럼에 결과물을 결합하여 하나의 컬럼을 만들 수 있다. 

‘select 컬럼명 || ‘과’|| 컬럼명 as 합친칼럼명 from 테이블

​

--사원의 성과 이름을 합쳐서 fullname이라는 컬럼명으로 출력하는 구문은 다음과 같다.

select first_name||last_Name as fullname from employees; --두 컬럼의 값이 빈칸없이 합쳐진다.

select first_name||' '||last_Name as fullname from employees; -- 두 컬럼의 값이 빈칸 한칸 띄고 합쳐진다.

​

오라클에서 시간계산 하기

시간 계산 방법을 확인해 보자. 시간관련 date자료형은 연산을 통해서 시간 연산을 할 수 있다. 

현재 시간은 sysdate이며 정수 1은 하루를 의미 한다. 따라서, sysdate+1은 하루 지난 시간을 의미하고 sysdate-1은 하루 이전 시간을 의미한다. 

select sysdate+1 from dual; -- 현재시간 + 1은 다음날이 된다. 

select sysdate-1 from dual; -- 현재시간 - 1은 전날이 된다. 

1이 하루를 의미하므로 1를 24로 나누면 1/24이 되고 1시간이 된다.

 select to_char(sysdate, 'YYYY:MM:dd HH24:MI:SS') ,to_char(sysdate-1/24, 'YYYY:MM:dd HH24:MI:SS') from dual; 

select to_char(sysdate+1/24, 'YYYY:MM:dd HH24:MI:SS') ,to_char(sysdate-1/24, 'YYYY:MM:dd HH24:MI:SS') from dual;

 --현재시간 + 1/24은 1시간 후이다. 현재시간 - 1/24은 1시간 전이 된다.

1/24/60은 1분 1/24/60/60은 1초가 된다.

월이나 년 관련 데이터를 계산하려면 add_months()함수를 사용하여야 한다.

select add_months(sysdate,1) from dual; 1달후를 의미 하고 

select add_months(sysdate,-1) from dual; 1달전를 의미 한다. 

select add_months(sysdate,12) from dual; 1년후를 의미한다.

만약 일수 계산으로 하려고 한다면 다음과 같은 문제가 발생할 수 있다.

1달후를 30을 더해서 계산하면 1달이 31 29 28인 경우가 있어서 오류가 날 수가 있다.

마찬가지로 1년후를 365일을 더하면 1년이 366일 때가 있으므로 오류가 날 수 있다.

select last_day(sysdate) from dual; 오늘의 마지막 달의 일자 가 출력된다. 

월이면 31 2월이면 28이나 29 3월이면 31이 출력 된다.

사원이 회사에서 일한 총일수를 구하려면 입사날에서 현재시간을 빼면된다.

다음은 scott계정에 만들어져있는 emp 테이블을 사용하여 출력 구문을 써 보았다.

select ename, sysdate-hiredate from emp;

​

null 연산과 null값 변경 함수

null값을 가지고 연산을 하면 결과값은 null이 되어 생각과 다른 결과가 나오는 경우가 있다.

 null값을 다른 값으로 변경해서 원하는 결과가 나올 수 있도록 할 수 있는데 이때 사용하는 함수로 nvl, nvl2, decode가 있다.

 nvl(컬럼명,0) 컬럼명이 null일때 0를 출력 한다.

 nvl2(컬럼명, ‘notNull’, ‘null’) 컬럼이 null이 아니면 ‘notNull’이 null이면 ‘null’이 출력 된다.

 decode(컬럼명,null,0,컬럼명) 컬럼명이 가지고 있는 값이 null이면 0 아니면 컬럼명이 가지고 있는 값이 출력된다. 

​

--사원의 봉급과 커미션비율을 이용하여 사원이 1년 동안 받는 전체 금액을 구해보자. 봉급 salary는 월급에 해당하고 커미션은 1년간 받은 월급에 커미션 비율로 받는다. 

select salary,commission_pct,salary*12+salary*12*commission_pct from employees; 

-->실행해보면 null이 있어서 원하는 결과를 얻지 못한다.

select salary,nvl(commission_pct,0),salary*12+salary*12*nvl(commission_pct,0) from employees;

 --null 를 0으로 변경하여 원하는 결과를 얻을 수 있다.

 -- 다음은 다른 방법으로 사원이 1년 동안 받는 전체 금액에 해당한다. 

select salary, nvl2(commission_pct,commission_pct,0), salary*12 + salary*12*decode(commission_pct,null,0,commission_pct) from employees;

​

 --커미션을 받으면 yes 없으면 no가 출력 되도록 isCommition컬럼을 만들어 보자. 상위 3가지 방법을 이용해서 풀어보자.

 select nvl(commission_pct,'no') as isCommition from employees;

 --결과 자료형이 섞여 있어서<no에 반하는 yes 수치가 없다> 문제가 발생하여 동작하지 않는다.

--나머지는 문제없이 동작

select nvl2(commission_pct,'yes','no') as isCommition from employees;

select decode(commission_pct,null,'no','yes') isCommition from employees;

​

decode와 case 문법

decode(컬럼명, 값1,변경값1, 값2,변경값2…, ‘나머지경우변경값’); 

decode 다음에 오는 컬럼의 값이 값1이면 해당 컬럼값은 변경값1로 변경되고 값2이면 해당 컬럼값은 변경값2로 변경되고 매핑되는 값이 없을 때에는 나머지 겨우 변경값이 출력 된다.

--사원 테이블에서 10,20,30 부서는 숫자+ ‘부서’ 그 밖에 부서는 ‘나머지부서’가 출력 되도록 쿼리를 구현해 보자.

select decode(department_id,10,'10번 부서', 20,'20번 부서', 30,'30번 부서','나머지부서') from employees;

​

SELECT 컬럼명 , CASE WHEN 조건식1 THEN 값1 WHEN 조건식2 THEN 값2 WHEN 조건식3 THEN 값3 ELSE 값4 END AS 별명 from employees;

 decode같은 경우 1:1 맵핑이지만 case같은 경우는 범위 맵핑이 가능하다. case문은 when 다음에 오는 조건에 만족하는 값으로 대체되고 없을 경우 else 부분의 값으로 대체된다. 

case문을 이용하여 커미션 퍼센테이지를 상중하로 분류는 쿼리문은 다음과 같다.

-----------------------------------------------------------------------------

select case when commission_pct <=0.1 then '하'

when commission_pct <=0.2 then '중'

when commission_pct >0.2 then '상'

when commission_pct is null then 'null이다'

else '없음' end as PCT

from employees;

--------------------------------------------------------------------------------

​

and or not 논리 연산자

where 절에 논리 연산를 이용해서 여러 비교 조건을 이용하여 한번에 검색할 수 있다. 

and 연산은 여러 조건들이 모두 참일때 해당 데이터를 읽어 온다. 

or 연산은 여러 조건들 중에 하나라도 참이면 해당 데이터를 읽어 온다. 

not 연산은 조건에 맞지 않는 경우에 데이터가 출력된다. 

where a > 0 and b > 0 and c > 0 과 같이 기술 한다면 3가지 조건이 모두 참일 때만 해당 데이터가 출력이 된다. 나이가 50이면서 남자인 데이터 두 조건다 만족해야 데이터를 출력하고 싶을때 and를 사용 한다. 

age=50 and gender= ‘man’ 

where a > 0 or b > 0 or c > 0 와 같이 기술 한다면 3가지 조건중 하나라도 참이 있으면 해당 데이터가 출력이 된다. 나이가 50이거나 남자인 데이터 두 조건 중 하나만 만족하면 해당 데이터가 출력된다. 

age=50 or gender= ‘man’ 

where a!=0, where not a=0 -->a컬럼의 값이 0이 아닌 경우에 데이터가 출력 된다.

​

--월급이 8000 초과 이면서 10000 미만인 사원의 정보를 출력하는 구문은 다음과 같다.

select * from employees where salary>8000 and salary<10000; 

--월급이 7000이하 이거나 10000초과인 사원의 정보를 출력하는 구문은 다음과 같다.

select * from employees where salary<=7000 or salary>10000; 

--부서가 80이 아닌 사원 정보를 출력하는 구문은 다음과 같다.

select * from employees where department_id!=80;

select * from employees where not department_id=80;-- 동일한 의미를 갖는 코드다.

- -커미션을 받으면서 2008년 이전에 입사한 사원정보를 출력하는 구문은 다음과 같다.

select * from employees where hire_date < '2008-01-01' and commission_pct is not null;

--2008년을 포함하고 싶으면 where hire_date < '2009-01-01; 과 같이 하면된다. 

-- 대륙 아이디가(REGION_ID) 1, 3, 4인 나라 정보를 출력하는 구문은 다음과 같다.

select * from countries where region_id=1 or region_id=2 or region_id=4;

​

between 연산자

between은 특정 컬럼의 범위 데이터를 쉽게 구하기 위해서 사용 한다.

where 컬럼 between a and b --a,b를 포함한 사이값을 찾는데에 사용한다. 

where 컬럼 not between a and b --a,b를 포함한 사이값을 제외한 모든 데이터를 찾는다. 

​

--연봉이 8000보다 같거나 많고 10000보다 같거나 작은 사원 정보를 출력하는 구문은 다음과 같다.

 select * from employees where salary between 8000 and 10000;

 select * from employees where salary >= 8000 and salary<=10000; 

--연봉이 7000 미만 이거나 10000초과인 사원 정보를 출력하는 구문은 다음과 같다.

select * from employees where salary not between 7000 and 10000; 

select * from employees where salary < 7000 or salary>10000; 

--사원의 이름이 E~G로 시작하는 사원정보를 출력하는 구문은 다음과 같다.

select * from employees where first_name between 'E' and 'H' and first_name != 'H'; 

select * from employees where first_name >= 'E' and first_name <'H' ;

--between을 이용해서 문자열(ex 사원이름)을 검색할때

첫번째 이름이 A~C인 사람을 검색하고싶으면

select * from 테이블명 where first_name between 'A' and 'D(원하는 검색최대값+1인 D)' and first_name!='D';

를 해주는게 좋다.

이유는 사원이름이 ABC, BCA, CEE, CZZ가 있다면

between 'A' and 'C' 를 하면

앞에 한 글자만 C만 조회해서 CEE, CZZ는 C보다 큰 값이라 검색이 안된다.

억지로 between 'A' and 'C'를 하고싶으면

첫글자가 C인 이름중 최대값인 CZZ를 넣어서

between 'A' and 'CZZ' 로 해줘야 정상적으로 출력가능해서

이렇게 불편하게 하는거보단

원하는 최대 검색값인 C의 다음인 D로 검색을 하고 뒤에 조건 and first_name!='D' 을 넣어서

잘라주는게 깔끔하기 때문이다.

---------------------------------------------------------------------------------------------------------------------

--위와 같이 각각의 예제에 해당하는 두개의 코드들은 동일한 결과값이 출력되지만 between 연산자를 이용한 구문이 좀 더 직관적으로 이해도 쉽게 할 수 있고, 표현도 간결하게 할 수 있다.

​

 -- 사원의 입사일이 2004년 5월 20일 ~ 2007년 10월 10일까지의 사원 정보를 출력하는 구문은 다음과 같다.

 select * from employees where hire_date between '2004-05-20' and '2007-10-10';

​

in 연산자

in 연산자는 여러 개의 값 중 하나의 값이 포함되어 있으면 해당 데이터를 선택한다.

컬럼 in (값1,값2,값3) 해당 컬럼의 값으로 값1,값2,값3중 하나를 가지고 있으면 출력 된다.

컬럼 not in (값1,값2,값3) 해당 해당 컬럼의 값으로 값1,값2,값3중 하나를 가지고 있으면 출력되지 않는다.

​

--커비션 비율이 0.1,0.25,0.2,0.3 갑중 하나를 가진 사원정보를 출력하는 구문은 다음과 같다.

 select * from employees where commission_pct =0.1 or commission_pct =0.25 or commission_pct=0.2 or commission_pct=0.3;

select * from employees where commission_pct in (0.1,0.25,0.2,0.3);

--커비션 비율이 0.1,0.25,0.2,0.3가 아닌 사원정보를 출력하는 구문은 다음과 같다.

select * from employees where commission_pct !=0.1 and commission_pct !=0.25 and commission_pct!=0.2 and commission_pct!=0.3; --null은 제외되어 출력됨

 select * from employees where commission_pct not in (0.1,0.25,0.2,0.3); --null은 제외되어 출력됨 

--출력 데이터 개수를 확인하여 기술하면 잘못된 데이터가 기술 된다.

select * from employees; --107행 검색

select * from employees where commission_pct !=0.1 or commission_pct !=0.25 or commission_pct!=0.2 or commission_pct!=0.3;--35행검색(null값 제외한 모든값)

 모든 데이터가 선택 될 것 같지만 null값은 선택되지 않는다. null이 포함된 컬럼은 항상 조심하자.

 select * from employees where commission_pct is not null;

--대륙 아이디가(REGION_ID) 1, 3, 4가 아닌 나라 정보를 출력하는 구문은 다음과 같다.

select * from countries where region_id not in(1,3,4); --2인 나라만 검색된다.

 --부서가 80,50,null인 사원정보를 출력하는 구문은 다음과 같다.

select * from employees where department_id in (50,80,null); --null 출력 안됨 79행 검색

select * from employees where department_id in (50,80) or department_id is null; --80행 검색

select * from employees where nvl(department_id,0) in (50,80,0); --null을 포함하여 출력하고 싶을때 null처리 함수를 사용한다.80행 검색

​

like 연산자 

like연산자는 부분 문자열을 이용해서 원하는 문자열을 찾을 수 있다.

where 컬럼명 like ‘부분 문자열’ 

부분문자열에 %는 문자가 없거나 하나 이상의 어떤 문자가 와도 상관 없다는 의미로 사용되고 

밑줄 _ 은 반드시 하나의 어떤 문자가 와야 할때 사용된다.

where 컬럼명 not like ‘부분 문자열’ 부분 문자열에 해당하지 않는 문자열을 출력한다. 

‘hi’ 해당 컬럼 문자열이 hi인 데이터만 검색 

‘hi%’ hi로 시작하는 모든 문자열 

‘%hi’ hi로 끝나는 모든 문자열 

‘%hi%’ hi가 들어간 모든 문자열 

‘%%’ 모든 문자열 

‘_ _’ 글자수가 2개인 모든 문자열 

‘_hi’ 3글자인데 hi로 끝나는 모든 문자열 

‘hi_’ 3글자인데 hi로 시작하는 모든 문자열 

‘_hi_’ 4문자이고 두번째위치에 hi가 들어간 모든 문자열 

‘_ _%’ 두글자 이상의 모든 데이터

​

--전화번호가 011로 시작하는 사원정보를 출력하는 구문은 다음과 같다.

select * from employees where phone_number like '011%';

-- 이메일 주소 앞에서 3번째 문자가 E인 사원정보를 출력하는 구문은 다음과 같다.

select * from employees where email like'__E%'; 

--job title에 ‘Account’가 들어가 있는 직업정보를 출력하는 구문은 다음과 같다.

select * from jobs where job_title like '%Account%'; 

--전화번호에 .1343. 이 들어가지 않은 모든 사용자를 출력하는 구문은 다음과 같다.

select * from employees where phone_number not like'%.1343.%'; 

--이름에 알파벳 a,A가 들어 있는 사원정보를 출력하는 구문은 다음과 같다.

select * from employees where first_name like '%A%' or first_name like '%a%';