import random
import colorsys


def generate_palette(count=5):
  palette = []

  for _ in range(count):
      hue = random.random()
      saturation = random.uniform(0.5, 0.9)
      value = random.uniform(0.6, 1.0)

      red, green, blue = colorsys.hsv_to_rgb(
          hue, saturation, value
      )

      r = int(red * 255)
      g = int(green * 255)
      b = int(blue * 255)

      hex_color = f"#{r:02X}{g:02X}{b:02X}"
      palette.append((hex_color, r, g, b))

  return palette


def save_palette(palette):
  with open("palette.txt", "w", encoding="utf-8") as file:
      file.write("Generated Color Palette\n")
      file.write("=======================\n")

      for color, r, g, b in palette:
          file.write(f"{color} | RGB({r}, {g}, {b})\n")

  print("\nPalette saved to palette.txt")


def main():
  print("=== Color Palette Generator ===")

  while True:
      try:
          count = int(input("\nHow many colors? (1-20): "))

          if 1 <= count <= 20:
              break

          print("Please enter a number between 1 and 20.")

      except ValueError:
          print("Please enter a valid number.")

  palette = generate_palette(count)

  print("\nYour Color Palette:")
  print("-------------------")

  for index, (color, r, g, b) in enumerate(palette, start=1):
      print(f"{index}. {color}  RGB({r}, {g}, {b})")

  save = input("\nSave palette to file? (y/n): ").lower()

  if save == "y":
      save_palette(palette)

  print("\nThank you for using Color Palette Generator!")


if __name__ == "__main__":
  main()
