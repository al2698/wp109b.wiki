# 應用範例解析
## requestAnimationFrame
該window.requestAnimationFrame（）方法告訴瀏覽器您希望執行動畫，並請求瀏覽器調用指定的函數以在下次重繪之前更新動畫。 該方法將回調作為在重繪之前調用的參數。

>注意：如果要在下次重繪時為另一幀設置動畫，則回調例程必須自己調用requestAnimationFrame（）。

只要您準備好在螢幕上更新動畫，就應該調用此方法。 這將請求在瀏覽器執行下一次重繪之前調用您的動畫函數。 回調次數通常為每秒60次，但根據W3C建議，通常會與大多數Web瀏覽器中的顯示刷新率相匹配。 當在後台選項卡或隱藏的
回調方法傳遞一個參數，一個DOMHighResTimeStamp，它指示由requestAnimationFrame（）start開始排隊的回調的當前時間。 該參數指示requestAnimationFrame（）排隊的回調開始觸發時的當前時間。 因此，在一個框架中有多個回調，每個回調都接收相同的時間戳，即使在計算每個先前的回調的工作負載期間已經過了時間。 此時間戳是十進位數，以毫秒為單位，但最小精度為1ms（1000μs）。

## requestAnimationFrame（）方法語法
```js
window.requestAnimationFrame(callback);
```
**參數**  
  **callback**  
一個參數，指定在更新動畫以進行下一次重繪時要調用的函數。 回調有一個參數DOMHighResTimeStamp，它指示了requestAnimationFrame（）開始觸發回調時的當前時間（從performance.now（）返回的時間）。  

**返回值**  
返回一個long整數值，即請求ID，用於唯一標識回調清單中的條目。 這是一個非零值，但您可能不會對其值做任何其他假設。 您可以向window.cancelAnimationFrame（）傳遞此值以取消刷新回調請求。