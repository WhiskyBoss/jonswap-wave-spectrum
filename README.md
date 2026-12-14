# JONSWAP 海浪譜合成 JONSWAP Wave Spectrum

單一自包含 `index.html`（零外部相依）的教學互動網站：由風速與吹程決定 JONSWAP 方向譜，
以隨機相位經二維逆 FFT 合成海面高度場，並交叉驗證譜矩 Hs 與合成海面 4√Var(η)。

## 功能

- Hasselmann 吹程關係：α = 0.076 X̃^(−0.22)、fp = 3.5(g/U10)X̃^(−0.33)，X̃ = gX/U10²。
- JONSWAP 譜 S(f)（γ 可調，γ = 1 退化為 Pierson–Moskowitz 譜形）；譜矩 m0/m1/m2 數值積分，
  給出 Hs = 4√m0、Tp、Tm01、Tm02、深水峰波長。
- 方向擴散 D(θ) ∝ cos^(2s)(θ−θ0)，以 Γ 函數（Lanczos）精確歸一化 ∫D dθ = 1。
- 波數空間譜 Ψ(kx,ky) = S(f)D(θ)(df/dk)/k（深水色散），隨機相位（種子可重現）、
  Hermitian 對稱、128×128 逆 FFT 合成 η(x,y)；Parseval 使 Var(η) 精確等於離散譜總能量。
- 播放模式以 ω = √(gk) 推進各分量相位，呈現波浪演化；可換隨機相位種子。
- 情境預設：中度海況、暴風長吹程、年輕風浪、Pierson–Moskowitz。
- `window.__app` 暴露核心函數（jonswapS、moments、spreading、gammaFn、fft1d/fft2d、
  buildCoefficients、synthesize 等）供測試。

## 免責聲明

非營利教育用途的教學模型；假設深水線性波與吹程受限風浪，經驗公式為簡化呈現，
合成海面為隨機相位示意，不可作為航行、工程設計或海象預報依據。
