# メモメモ_t

## 画像を貼る

### source
```
\begin{figure}[hbtp]
 \centering
 \includegraphics{hoge.eps}
 \caption{fuga \label{label}}
\end{figure}

// [clip,width=7.0cm]
```
### 画像の表
```
\begin{table}[htpbt]
\caption{hoge}
\label{fuga}
\center
\includegraphics[width=0.5\linewidth]{fig2.eps}
\end{table}
```


### 引用
```
\ref{label}
```

### png for eps
```
convert hoge.png hoge.eps
```

## 数式

### 括弧
こんな感じでleftとright
```
\left( \frac{1}{c} \right)
```

### ラプラス変換
```
\mathcal{L}[f]
\mathcal{L}^{-1} [f] /*逆ラプラス*/

/*L→Fでフーリエ変換*/ 
```

### 式番号

```
\begin{eqnarray}
   hogehoge
\end{eqnarray}
```

### ソースコード
`\usepackage{listings}`いれて

```
\begin{lstlisting}[basicstyle=\ttfamily\footnotesize, frame=single]

(ここにプログラムソース)

 \end{lstlisting}

```

### 破線
`|` を `:`に変更  `\usepackage{arydshln}`