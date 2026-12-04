# Running the Cubicle testers

This repo is public. It holds **no app code and no passwords**:
- The app is downloaded from prebuilt EAS test builds. Their links are in the `BUILD_ARGS` secret (`<apk url> <ios .tar.gz url>`).
- The test login is baked into those builds from EAS secrets. Testers tap **Use test account**.
- Reports are encrypted. Only this PC has the private key: `%USERPROFILE%\.mobile-agent-testers\`.

## One-time setup
1. In `C:\laragon\www\cubicle-app-testers`, run `.\setup.ps1`. It creates the key pair, `ARTIFACT_PASSPHRASE` and the Claude token secret.
2. Store the test login as EAS secrets, in the `development` environment, which only the `agent-test` profile uses:
   ```
   npx eas-cli env:create --environment development --name EXPO_PUBLIC_TEST_EMAIL --value <email> --visibility plaintext
   npx eas-cli env:create --environment development --name EXPO_PUBLIC_TEST_PASSWORD --value <password> --visibility sensitive
   ```
3. Build the two test apps from `C:\laragon\www\sylera-mobile`:
   ```
   npx eas-cli build -p android --profile agent-test
   npx eas-cli build -p ios --profile agent-test
   ```
4. Save their links:
   ```
   gh secret set BUILD_ARGS --body "<apk url> <ios tar.gz url>"
   ```

## Run
```
gh workflow run agent-testers.yml \
  -f brief=briefs/cubicle.md -f app_id=com.sylera.erp \
  -f android_build='set -- $BUILD_ARGS_SECRET; curl -fsSL -o app.apk "$1"' -f apk_path=app.apk \
  -f ios_build='set -- $BUILD_ARGS_SECRET; curl -fsSL -o ios.tgz "$2" && mkdir -p iosx && tar xzf ios.tgz -C iosx && mv "$(find iosx -maxdepth 3 -name "*.app" | head -1)" Cubicle.app' \
  -f ios_app_path=Cubicle.app \
  -f android_personas=anna,malik,grace,lucia,ravi \
  -f ios_personas=clara,jonas,noah,sven
```
- **Coverage:** small and large phones, 2× text, dark mode, a tablet, iPhone SE, iPad, the largest accessibility text, and reduced motion.
- **Cost:** about $0.15–0.55 per phone (Claude), so about $2–5 for these 9 phones. GitHub runners are free on a public repo.
- **Cheaper run:** add `-f model=haiku`.

## Results
```
bash scripts/collect.sh <run id>        # decrypts into runs/<id>/SUMMARY.md
python scripts/dashboard.py runs/<id>    # screen map and tap heat map, on this PC only
```

## Screen tour on Samsung sizes and every iPhone (Dec 2026)
`briefs/cubicle-screens.md` opens every screen once and reports layout problems. Phones are in `personas.json`:
- **Android** (`sa_*`): Samsung-sized screens (the emulator boots as pixel_6, then `scripts/android/run_agent.sh` sets the Samsung size and density with `wm size`/`wm density`) (A05, S24, S24 Ultra, Z Flip, Z Fold inner, Tab S9), Android 7 to 16, text x0.85 to x2.0, light and dark. Stock Android at the same size and density, not Samsung's One UI. Android 7–9 have no system dark mode, so those run light. Android 7 (`sa_a05_a7`) never finished booting on GitHub (run 47216217925, 2 h), so it is left out.
- **iOS** (`ip_*`): iPhone SE, 16e, 16, 16 Plus, 16 Pro, 16 Pro Max, iPad mini and iPad Pro on iOS 18 (the only version on GitHub's Macs), text sizes from small to accessibility XXXL, light and dark.

First run (8 phones), then the rest:
```
gh workflow run agent-testers.yml \
  -f brief=briefs/cubicle-screens.md -f app_id=com.sylera.erp \
  -f android_build='set -- $BUILD_ARGS_SECRET; curl -fsSL -o app.apk "$1"' -f apk_path=app.apk \
  -f ios_build='set -- $BUILD_ARGS_SECRET; curl -fsSL -o ios.tgz "$2" && mkdir -p iosx && tar xzf ios.tgz -C iosx && mv "$(find iosx -maxdepth 3 -name "*.app" | head -1)" Cubicle.app' \
  -f ios_app_path=Cubicle.app \
  -f android_personas=sa_s24_a11,sa_flip_a13,sa_fold_a14,sa_tab_a14 \
  -f ios_personas=ip_se_small,ip_16promax,ip_ipadmini
```
Rest: `android_personas=sa_a05_a8,sa_a05_a9,sa_a05_a13,sa_s24_a10,sa_s24_a15,sa_ultra_a12,sa_ultra_a16,sa_flip_a12l,sa_fold_a15,sa_tab_a16` and `ios_personas=ip_se_ax3,ip_16e,ip_16,ip_16plus,ip_16pro,ip_ipadpro`.
