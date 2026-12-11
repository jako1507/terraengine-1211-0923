# TERRA Engine v1.3

Android (arm64-v8a) uchun 100% C++20 / OpenGL ES dvigatel. Java/Kotlin yo'q:
faqat `android.app.NativeActivity` + `android_native_app_glue`.

## v1.3 — "ilova ochilishi bilan chiqib ketardi" tuzatildi

Sabab: qurilma GLES 3.2 bermasa, `#version 320 es` shaderlar kompilyatsiya
bo'lmasdi -> `Renderer::init` false -> `android_main` return -> Activity yopiladi.

Tuzatishlar:
1. `renderer/GLUtils.h` — `detectCaps()` GL_VERSION dan ES major/minor, maxTex,
   floatRT ni o'qiydi. `versionize()` 3.2 bo'lmasa `#version 320 es` -> `300 es`.
   Barcha shaderlar ES 3.0 bilan mos (gl_VertexID, VAO, sampler2DShadow, FBO).
2. `platform/AndroidPlatform.cpp` — EGL: 3 konfiguratsiya (DS24+S8 / D16 / depthsiz)
   va 3 kontekst (3.2 / 3.1 / 3.0). `eglBindAPI`, `EGL_NATIVE_VISUAL_ID` bilan
   `ANativeWindow_setBuffersGeometry`. `glReady()`, `glMajor()`, `glMinor()`.
3. `renderer/ShadowMap.cpp` — FBO to'liq bo'lmasa yoki shader yiqilsa:
   1x1 `GL_DEPTH_COMPONENT24` + `COMPARE_FUNC=GL_ALWAYS` fallback (soya = 1.0),
   `begin/draw/end` no-op. Renderer endi soya uchun yiqilmaydi.
4. `renderer/PostProcessor.cpp` — RGBA16F FBO to'liq bo'lmasa RGBA8 ga qayta
   quradi; `ok()` false bo'lsa renderer to'g'ridan-to'g'ri ekranga chizadi.
5. `renderer/Renderer.cpp` — PBR link yiqilsa sodda (lambert+spec) program;
   `materials.empty()` guard; post/shadow ixtiyoriy.
6. `renderer/DebugText.h/.cpp` (YANGI) — 5x7 bitmap font: GL HUD va
   `ANativeWindow_lock` bilan CPU xato ekrani (EGL umuman yo'q bo'lsa ham).
7. `main.cpp` — SAFE MODE: init yiqilsa ham Activity yashaydi, sabab ekranda.
   HUD: ES versiya, FPS, body, contact, draw call, post/shadow holati.
8. `app/build.gradle` — `useLegacyPackaging true` (manifest extractNativeLibs
   bilan mos), versionName 1.3.

## v1.2 — NDK kompilyatsiya xatolari
- `ALooper_pollAll` obsoleted -> `ALooper_pollOnce` drain-sikli.
- `glDrawBuffer` (desktop GL) -> `glDrawBuffers(1, drawBufs)`.

## v1.1 — CI
- `android-actions/setup-android` olib tashlandi (Google `tools` paketini
  to'xtatdi -> sdkmanager exit 1). Runner sdkmanager to'g'ridan-to'g'ri.
- Build logi Annotations'ga chiqadi.

## Qurish
    gradle assembleRelease --no-daemon --stacktrace
    adb install -r app/build/outputs/apk/release/app-release.apk
    adb logcat -s TERRA

## Ekranda
Normal: yuqori chapda HUD (ES x.y / FPS / BODY / CONTACT / DRAW).
Muammo: qizil SAFE MODE + sabab. Ilova hech qachon o'z-o'zidan yopilmaydi.

## Boshqaruv
1 barmoq surish = kamera orbitasi; 2 barmoq = zoom; qisqa tegish = raycast impuls.

## Cheklovlar (halol)
Bitta soya kaskadi, box-box manifold approksimatsiyasi, kontakt yechimi ketma-ket
(generatsiya parallel), IBL/SSR/TAA yo'q, PNG 8-bit non-interlaced.
Bu ixcham, ishlaydigan poydevor - Unreal/Frostbite darajasi emas.
