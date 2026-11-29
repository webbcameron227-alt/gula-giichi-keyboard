Gʌla Giichi 1.0 — build source, not an installable package yet.
On a computer with Node.js 22: npm install -g @keymanapp/kmc
Run: kmc build gula_giichi.kmn
Then: kmc build gula_giichi.kps
Alternatively upload all project files (including .github/workflows/build.yml) to a GitHub repository. Actions runs the compiler and, on success, provides the KMP in its artifact ZIP. Extract the KMP on iPhone and import it in Keyman.
Compiler not executed in this environment; build success is unverified. Flag theme and prediction not implemented.
