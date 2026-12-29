---
title: サンプリングした反射方向の確率密度関数を導出
description: マイクロファセット法線をサンプリングして得る反射方向の確率密度関数を，写像とヤコビアンから分布によらない形で導出し，具体例として GGX に適用する
date: 2026-12-29T09:00:00+09:00
categories:
  - math
  - computergraphics
draft: false
modified: 2026-12-29T13:01:55+09:00
---

## はじめに

この記事では，乱数からマイクロファセット法線を生成し，その法線で反射方向を求める場合の確率密度関数（PDF）を導出する．まず特定の分布は仮定せず一般形を導き，次に具体例として GGX の NDF サンプリングを適用する．

求める一般形は次の式である．

$$
p_{o}(\boldsymbol{o})
=\frac{p_{h}(\boldsymbol{h})}{4\langle\boldsymbol{h},\boldsymbol{i}\rangle}
$$

ここで $\boldsymbol{i}$ は 与えられる方向，$\boldsymbol{o}$ は反射方向，$\boldsymbol{h}$ はサンプリングするマイクロファセット法線であり，$\boldsymbol{i}$ と $\boldsymbol{o}$ の半方向に一致する．詳しい記号は次節にまとめる．

導出は 2 段階に分ける．

1. $(u, v)$ からマイクロファセット法線 $\boldsymbol{h}$ を生成する（サンプリング方法に依存）
2. 法線 $\boldsymbol{h}$ で反射して方向 $\boldsymbol{o}$ を得る（反射の幾何だけで決まる）

どちらの段階でも，写像で変数を移しても確率は変わらないことを利用する（測度論でいう押し出し測度（pushforward measure））．

$$
p_{uv}(u,v)\,dudv
=p_{h}(\boldsymbol{h})\,d\omega_{h}
=p_{o}(\boldsymbol{o})\,d\omega_{o}
$$

## 記号

$$
\begin{array}{c|l}
\text{記号} & \text{意味}\\
\hline
\boldsymbol{n} & \text{マクロ表面の法線}\\
\boldsymbol{i} & \text{与えられる方向}\\
\boldsymbol{o} & \text{反射方向}\\
\boldsymbol{h} & \text{サンプリングするマイクロファセット法線（半方向）}\\
p_{h},\,p_{o} & \boldsymbol{h},\,\boldsymbol{o}\ \text{の立体角に関する PDF}\\
\theta_{h},\,\phi_{h} & \boldsymbol{n}\ \text{を基準軸とした}\ \boldsymbol{h}\ \text{の角度}\\
\theta^{*}_{h},\,\phi^{*}_{h} & \boldsymbol{i}\ \text{を基準軸とした}\ \boldsymbol{h}\ \text{の角度}\\
\theta^{*}_{o},\,\phi^{*}_{o} & \boldsymbol{i}\ \text{を基準軸とした}\ \boldsymbol{o}\ \text{の角度}\\
\end{array}
$$

## 乱数から法線へ

法線 $\boldsymbol{h}$ を，$\boldsymbol{n}$ を基準軸とする球面座標 $(\theta_{h},\phi_{h})$ で表し，サンプリングを写像 $f_{1}\colon(u,v)\mapsto(\theta_{h},\phi_{h})$ とする．面積測度の変換には，逆写像 $f^{-1}_{1}$ のヤコビ行列を使う．

$$
J_{f^{-1}_{1}}
=\frac{\partial(u,v)}{\partial(\theta_{h},\phi_{h})}
,\quad
dudv
=\left|\det{J_{f^{-1}_{1}}}\right|\,d\theta_{h}d\phi_{h}
$$

![Fig. 1. n を基準軸とする座標系](fig-1.png)

上の式と立体角測度 $d\omega_{h}=\sin{\theta_{h}}\,d\theta_{h}d\phi_{h}$ を $p_{uv}(u,v)\,dudv=p_{h}(\boldsymbol{h})\,d\omega_{h}$ に代入すると，

$$
p_{h}(\boldsymbol{h})
=p_{uv}(u(\theta_{h},\phi_{h}),v(\theta_{h},\phi_{h}))\frac{\left|\det{J_{f^{-1}_{1}}}\right|}{\sin{\theta_{h}}}
$$

## 法線から反射方向へ

法線 $\boldsymbol{h}$ による反射を，写像 $f_{3}\colon\boldsymbol{h}\mapsto\boldsymbol{o}$ とする．

$$
\boldsymbol{o}
=2\langle\boldsymbol{h},\boldsymbol{i}\rangle\boldsymbol{h}-\boldsymbol{i}
,\quad
\boldsymbol{h}
=\frac{\boldsymbol{i}+\boldsymbol{o}}{\|\boldsymbol{i}+\boldsymbol{o}\|}
$$

ここでは，$\langle\boldsymbol{h},\boldsymbol{i}\rangle\gt 0$ の範囲で考える．  

$\boldsymbol{i}$ を基準軸（$\boldsymbol{z}=\boldsymbol{i}$）にとり，角度の対応を写像 $f_{2}\colon(\theta^{*}_{h},\phi^{*}_{h})\mapsto(\theta^{*}_{o},\phi^{*}_{o})$ とする．$\boldsymbol{h}$ は $\boldsymbol{i}$ と $\boldsymbol{o}$ を二等分するので，

$$
\theta^{*}_{o}
=2\theta^{*}_{h}
,\quad
\phi^{*}_{o}
=\phi^{*}_{h}
$$

である．

![Fig. 2. i を基準軸とする座標系](fig-2.png)

::: {.callout-note}
GeoGebra のレンダリングに問題があり，方位角にずれがあるように見えるが，実際の値は一致している．
:::

したがって，逆写像 $f^{-1}_{2}$ のヤコビ行列は次のようになる．

$$
J_{f^{-1}_{2}}
=\frac{\partial(\theta^{*}_{h},\phi^{*}_{h})}{\partial(\theta^{*}_{o},\phi^{*}_{o})}
=
\begin{bmatrix}
\frac{1}{2} & 0\\
0 & 1
\end{bmatrix}
,\quad
\left|\det{J_{f^{-1}_{2}}}\right|
=\frac{1}{2}
,\quad
d\theta^{*}_{h}d\phi^{*}_{h}
=\frac{1}{2}\,d\theta^{*}_{o}d\phi^{*}_{o}
$$

立体角測度の変換は $d\omega_{h}=\left|\det{J_{f^{-1}_{3}}}\right|\,d\omega_{o}$ である．$d\omega=\sin{\theta}\,d\theta d\phi$ より，

$$
\left|\det{J_{f^{-1}_{3}}}\right|
=\left|\frac{d\omega_{h}}{d\omega_{o}}\right|
=\left|\frac{\sin{\theta^{*}_{h}}\,d\theta^{*}_{h}d\phi^{*}_{h}}{\sin{\theta^{*}_{o}}\,d\theta^{*}_{o}d\phi^{*}_{o}}\right|
=\frac{1}{2}\frac{\sin{\theta^{*}_{h}}}{\sin{\theta^{*}_{o}}}
$$

ここで $\theta^{*}_{o}=2\theta^{*}_{h}$ と 2 倍角の公式を使うと，$\cos{\theta^{*}_{h}}=\langle\boldsymbol{h},\boldsymbol{i}\rangle$ より，

$$
\left|\det{J_{f^{-1}_{3}}}\right|
=\frac{1}{2}\frac{\sin{\theta^{*}_{h}}}{\sin{\theta^{*}_{o}}}
=\frac{1}{2}\frac{\sin{\theta^{*}_{h}}}{\sin{2\theta^{*}_{h}}}
=\frac{1}{4\cos{\theta^{*}_{h}}}
=\frac{1}{4\langle\boldsymbol{h},\boldsymbol{i}\rangle}
$$

## 一般形

$p_{h}(\boldsymbol{h})\,d\omega_{h}=p_{o}(\boldsymbol{o})\,d\omega_{o}$ に，これまでの結果を代入する．

$$
p_{o}(\boldsymbol{o})
=\frac{p_{h}(\boldsymbol{h})}{4\langle\boldsymbol{h},\boldsymbol{i}\rangle}
=p_{uv}(u(\theta_{h},\phi_{h}),v(\theta_{h},\phi_{h}))\frac{\left|\det{J_{f^{-1}_{1}}}\right|}{4\sin{\theta_{h}}\cos{\theta^{*}_{h}}}
$$

実装では，$\langle\boldsymbol{h},\boldsymbol{i}\rangle\le 0$ となる法線と，$\langle\boldsymbol{n},\boldsymbol{o}\rangle\le 0$ となる反射方向の寄与を $0$ とする．

## GGX の場合

例として，等方性 GGX の NDF サンプリングに適用する．

### NDF と法線の PDF

等方性 GGX の NDF は次の式である．

$$
D(\boldsymbol{h})
=\frac{\alpha^{2}}{\pi\cos^{4}{\theta_{h}}(\alpha^{2}+\tan^{2}{\theta_{h}})^{2}}
=\frac{\alpha^{2}}{\pi(\cos^{2}{\theta_{h}}(\alpha^{2}-1)+1)^{2}}
$$

$D$ は次の正規化条件を満たす．

$$
\int_{\Omega^{+}}D(\boldsymbol{h})\langle\boldsymbol{n},\boldsymbol{h}\rangle\,d\omega_{h}
=1
$$

### サンプリング式と逆変換

粗さを $\alpha\gt 0$ とする．サンプリング $f_{1}$ は次の式で与えられる．

$$
\theta_{h}
=\arccos{\sqrt{\frac{1-u}{u(\alpha^{2}-1)+1}}}
,\quad
\phi_{h}
=2\pi v
$$

逆写像 $f^{-1}_{1}$ は次のようになる．

$$
u
=\frac{1-\cos^{2}{\theta_{h}}}{\cos^{2}{\theta_{h}}(\alpha^{2}-1)+1}
,\quad
v
=\frac{\phi_{h}}{2\pi}
$$

### 法線の PDF

乱数は一様なので $p_{uv}=1$ である．したがって，

$$
p_{h}(\boldsymbol{h})
=\frac{\left|\det{J_{f^{-1}_{1}}}\right|}{\sin{\theta_{h}}}
=\frac{\alpha^{2}\cos\theta_{h}}{\pi\left(\cos^{2}\theta_{h}(\alpha^{2}-1)+1\right)^{2}}
=D(\boldsymbol{h})\langle\boldsymbol{n},\boldsymbol{h}\rangle
$$

### 反射方向の PDF

一般形に代入して，次を得る．

$$
p_{o}(\boldsymbol{o})
=\frac{D(\boldsymbol{h})\langle\boldsymbol{n},\boldsymbol{h}\rangle}{4\langle\boldsymbol{h},\boldsymbol{i}\rangle}
$$

## References

- Walter, B. (2005). *Notes on the Ward BRDF* (Technical Report No. PCG-05-06). Cornell University, Program of Computer Graphics. <https://www.graphics.cornell.edu/~bjw/wardnotes.pdf>
