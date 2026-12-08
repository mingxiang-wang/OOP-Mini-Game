
# 一.程式介紹:

## 分成六個獨立的原始碼檔案，分別為Piece.h、Constants.h、Board.h、Piece.cpp、Board.cpp、main.cpp

### Constants.h : 基礎定義	定義遊戲通用的常數。包含棋子的顏色（紅、黑、無）與等級（帥到兵）。它是所有檔案的基礎，確保大家對「紅方」或「帥」的定義是一致的。

### Piece.h :	棋子規格書	宣告 Piece 類別。定義一顆棋子該有的屬性（它是誰、翻開了沒）與行為（翻面、取得名字）。

### Piece.cpp	: 棋子行為實作	負責處理棋子的具體細節。

### Board.h	: 棋盤管理員宣告	宣告 Board 類別。

### Board.cpp : 負責隨機發牌、玩家移動與吃子規則驗證。

### main.cpp :　負責與玩家互動。
<br>
<br>

# 二.遊戲操作與規則說明（圖文講解）:
<img width="960" height="528" alt="image" src="https://github.com/user-attachments/assets/85737f6b-cf2e-4cdd-930c-270c098f4efa" />

### 輸入f (意旨flip)<br>
### 輸入行列翻開棋子
<img width="960" height="539" alt="image" src="https://github.com/user-attachments/assets/c4351f0e-33f7-4b61-a17c-1cdfc51db03c" />

### 輸入m (意旨move)<br>
### 輸入原本位置的行列<br>
### 輸入目標位置的行列

<br>
<br>


# 三.吃子規則講解 :
## 一般吃子規則 : 
### 棋子大小順序 -> 帥(將)＞仕(士)＞相(象)＞俥(車)＞傌(馬)＞炮(包)＞兵(卒)。


<br>

## 特殊吃子規則 : 
### 1. 兵可以吃將軍，同理卒可以吃帥。
### 2. 炮(包)可以無視權重吃子，炮（包）可以無視權重吃子，但必須與目標在同一行或同一列，且中間剛好隔一顆棋子。

<br>
<br>


# 四.難題及如何解決 :
### 過程中遇見了炮(包)的吃子方式的問題，其吃子方法和其他不同，需另外寫一個函式判斷是否能做移動及吃子，當初發現炮無法跨棋子吃，我的解決方法是，如果玩家輸入要移動的第一個棋子是炮，就進入函式判斷，若第一個位置到第二個位置的中間剛好等於一個棋子，且兩格在同一行或列、第二格有敵方棋子 ，則吃子成立，否則輸出"Invalid Move!"。

<br>
<br>


# 五.遊玩連結 :
這是利用線上C++平台製作的遊玩環境，進入網址且按下上方綠色Run即可遊玩。
[點此開啟 OnlineGDB 線上遊玩](https://onlinegdb.com/YMxHneIT9)
<br>
<br>


# 六.程式畫面截圖:
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/23273ac9-b993-4a2e-9ea5-a662701b7c32" />
