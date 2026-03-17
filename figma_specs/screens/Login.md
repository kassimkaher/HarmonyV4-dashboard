# Screen: Login
- nodeId: 760:9026 (dark) / 760:9027 (light)
- Platform: Mobile (390px width)
- Theme: Dual — Dark default, Light alt

---

## Screen 1: Login Form

### Layout: Column, full height
- Background: `bgPrimary` (#151515 dark / #FFFFFF light)

### Component Tree:

1. **GradientHeader** — height: ~220px
   - Background: Linear gradient 135deg `#A78BFA → #F9A8D4 → #FDE68A`
   - Bottom-left radius: 32px
   - Contains:
     - StatusBar (system)
     - Row: [StackIcon 32×32 white] + "Harmony" (titleLarge, white, 600) — left-aligned, padding: 24px 20px
     - "Your HR portal" (bodyMedium, white opacity 0.8)

2. **ContentCard** — bg: `bgPrimary`, padding: 24px 20px, radius: 0 (fills rest)
   - "Welcome" (displayLarge, 28px/700, textPrimary)
   - "Sign in to your account" (bodyMedium, 14px/400, textSecondary) — margin-top: 4px

3. **Form** — margin-top: 32px, gap: 16px
   - **Label**: "Email Address" (labelMedium, 12px/600, textSecondary)
   - **EmailInput** — height: 52px, radius: 12px, bg: bgTertiary
     - Leading icon: person outline, 20px, textSecondary
     - Placeholder: "you@company.com"
   - **Label**: "Password" (labelMedium, 12px/600, textSecondary)
   - **PasswordInput** — height: 52px, radius: 12px, bg: bgTertiary
     - Leading icon: dots/lock, 20px, textSecondary
     - Trailing icon: eye toggle, 20px, textSecondary
     - Placeholder: "••••••••"
   - **ForgotPassword** — right-aligned text, "Forgot password?", labelMedium, primary color `#7C3AED`

4. **LoginButton** — margin-top: 24px
   - Full width, height: 52px, radius: 12px
   - bg: `#7C3AED`, text: "Login" (labelLarge, 14px/600, white)

5. **BiometricsOption** — margin-top: 20px, centered
   - Row: [fingerprint icon 20px] + "Or use biometrics" (bodyMedium, textSecondary)
   - Tappable area

6. **BottomSafeArea** — system

---

## Screen 2: Enable Biometrics (Post-Login)

### Layout: Column, centered vertically, bg: bgPrimary

1. **FingerprintIcon** — 96×96px, radius: 24px, bg: bgTertiary, centered
   - Fingerprint icon: 48px, textPrimary

2. **Title** — "Enable Biometrics" (displayLarge, 28px/700, textPrimary) — margin-top: 24px, centered

3. **Subtitle** — "Use your biometrics for faster and more secure sign-in next time"
   - (bodyMedium, 14px/400, textSecondary) — centered, max-width: 280px

4. **EnableButton** — margin-top: 40px
   - Full width, height: 52px, radius: 12px
   - bg: `#7C3AED` (dark) / `#6B4FC0` (light), text white
   - Label: "Enable Biometrics"

5. **MaybeLaterButton** — margin-top: 12px
   - Full width, height: 52px, radius: 12px
   - Secondary style (bg: bgTertiary / transparent with border)
   - Label: "Maybe Later"
