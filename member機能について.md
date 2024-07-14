member.py

config下にattribute.jsonというファイルを作る

{
    "must": {
        "visible":["学年","血液型","好きな食べ物"],
        "invisible":["性別"]
    } 
}

上のように作り、ロールで表示したいものはvisibleに、したくないものinvisibleに書く