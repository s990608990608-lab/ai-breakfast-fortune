<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<title>AI早餐占卜師</title>
<style>
body{font-family:微軟正黑體;background:#fff8e8;padding:20px}
.wrap{max-width:700px;margin:auto;background:#fff;padding:20px;border-radius:15px}
button{width:100%;padding:10px;background:orange;color:#fff;border:0;border-radius:8px}
#result{margin-top:20px;padding:15px;background:#fff3cd;border-radius:10px}
</style>
</head>
<body>

<div class="wrap">

<h1>🍳 AI早餐占卜師</h1>

<h3>Q1 今天的心情？</h3>
<label><input type="radio" name="mood" value="開心">開心</label>
<label><input type="radio" name="mood" value="普通">普通</label>
<label><input type="radio" name="mood" value="疲累">疲累</label>

<h3>Q2 想吃什麼口味？</h3>
<label><input type="radio" name="taste" value="鹹" checked>鹹食</label>
<label><input type="radio" name="taste" value="甜">甜食</label>

<h3>Q3 飽足感？</h3>
<label><input type="radio" name="size" value="小">小</label>
<label><input type="radio" name="size" value="中" checked>中</label>
<label><input type="radio" name="size" value="大">大</label>

<h3>Q4 今天需要什麼？</h3>
<label><input type="radio" name="goal" value="活力" checked>活力</label>
<label><input type="radio" name="goal" value="療癒">療癒</label>
<label><input type="radio" name="goal" value="好運">好運</label>

<h3>Q5 預算？</h3>
<label><input type="radio" name="budget" value="50">50以下</label>
<label><input type="radio" name="budget" value="80" checked>50~80</label>
<label><input type="radio" name="budget" value="100">80以上</label>

<br><br>

<button onclick="fortune()">🔮 開始占卜</button>

<div id="result"></div>

</div>

<script>

const menu=[

["草莓吐司","甜","小",15,"奶茶","甜蜜開場",3],
["花生吐司","甜","小",20,"奶茶","元氣補給",4],
["巧克力吐司","甜","小",20,"奶茶","快樂能量",4],

["火腿蛋吐司","鹹","中",25,"紅茶","效率提升",4],
["鮪魚蛋吐司","鹹","中",30,"豆漿","活力滿滿",5],
["肉鬆蛋吐司","鹹","中",30,"紅茶","好運降臨",4],

["原味蛋餅","鹹","中",20,"紅茶","平穩順利",4],
["火腿蛋餅","鹹","中",25,"紅茶","步步高升",4],
["鮪魚蛋餅","鹹","中",30,"豆漿","貴人接近",5],
["培根蛋餅","鹹","大",30,"奶茶","戰鬥模式",5],

["火腿蛋漢堡","鹹","中",35,"紅茶","事半功倍",4],
["鮪魚蛋漢堡","鹹","中",40,"豆漿","機會來臨",5],
["豬排蛋漢堡","鹹","大",40,"奶茶","衝刺成功",5],

["火腿總匯","鹹","大",60,"咖啡","事事順心",5],
["鮪魚總匯","鹹","大",70,"豆漿","大吉大利",5],

["薯條","鹹","小",30,"紅茶","療癒時光",3],
["雞塊","鹹","小",30,"紅茶","放鬆一下",3],
["蘿蔔糕","鹹","中",25,"豆漿","穩定發揮",4]

];

function v(name){
return document.querySelector(`input[name="${name}"]:checked`).value;
}

function fortune(){

let taste=v("taste");
let size=v("size");
let budget=v("budget");
let mood=v("mood");
let goal=v("goal");

let list=menu.filter(x=>{

let pass=
budget==50 ? x[3]<=50 :
budget==80 ? x[3]<=80 :
true;

return x[1]==taste && x[2]==size && pass;

});

if(list.length==0) list=menu;

let food=list[Math.floor(Math.random()*list.length)];

let stars="★".repeat(food[6])+"☆".repeat(5-food[6]);

document.getElementById("result").innerHTML=`

<h2>🍳 今日早餐占卜結果</h2>

<p><b>推薦早餐：</b>${food[0]}</p>

<p><b>推薦飲料：</b>${food[4]}</p>

<p><b>價格：</b>$${food[3]}</p>

<p><b>今日心情：</b>${mood}</p>

<p><b>今日目標：</b>${goal}</p>

<p><b>關鍵字：</b>${food[5]}</p>

<p style="font-size:24px;color:orange">
${stars}
</p>

`;
}
</script>

</body>
</html>
