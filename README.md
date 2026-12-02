<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="GCD Calculator C#: Euclid's algorithm, step by step, for 2 to 4 numbers"></p>

A Windows desktop calculator for the greatest common divisor (GCD, *MCD* in Spanish) of two, three or four integers. It was built in January 2021 as coursework for the Number Theory course at Universidad Distrital Francisco José de Caldas.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- Opens on a menu where you pick 2, 3 or 4 numbers.
- Computes the GCD with Euclid's algorithm and prints every division (`a = b * q + r`) as the procedure.
- For 3 and 4 numbers it chains the algorithm pair by pair and shows each stage.
- Accepts only whole numbers and rejects empty fields or zeros with a warning.

## Stack

C# · Windows Forms · .NET Framework 4.7.2 · Visual Studio

## Run it

Untested since 2021. Windows only.

- Open `MCD.sln` in Visual Studio and press F5, or
- run the compiled build that is in the repo: `MCD/bin/Debug/MCD.exe`.

## Structure

```
MCD.sln               Visual Studio solution
MCD/
  Form1.cs            start menu (2, 3 or 4 numbers)
  Form2.cs            GCD of 2 numbers
  Form3.cs            GCD of 3 numbers
  Form4.cs            GCD of 4 numbers
  Validar.cs          digits-only input check
  bin/, obj/          compiled output, committed with the source
```

## Credits

Carlos Stiven Mora Hoyos.
