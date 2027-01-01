# escpos

Receipts for ESC/POS printers, the command language most thermal ticket printers speak. Written in Blood, with no
dependencies, no C code and no capabilities: it builds the bytes, and your program sends them.

```blood
let t = escpos.Ticket.new(escpos.Options.mm80())   // or mm58()
t.align(.Center)
t.size(2, 2)?
t.line("CAFÉ IRUÑA")
t.size(1, 1)?
t.align(.Left)
t.row("2 Café con leche", "3,60 €")
t.qr("https://example.com/t/123", module: 6)?
t.cut(.Partial)
let bytes = t.finish()
```

It has text in nine code pages, word wrapping, item and price rows, bold, underline, inverse and large type, seven
barcode types, QR codes, dithered images, paper cutting, the cash drawer, and paper and cover status.

## Install

```sh
blood pkg add github:anartz/escpos-blood@v0.1.0 --name escpos
```

## Try it

Needs Blood 0.0.30. From a clone:

```sh
blood test
blood build ticket.main -o ./ticket
./ticket 192.168.1.50:9100      # network printer
./ticket > /dev/usb/lp0         # USB printer on Linux
```

[examples/ticket](examples/ticket/ticket.blood) has the whole program.

## Safety

- **Text cannot become a command.** Customer names, notes and product names often come from outside. Control characters
  in them print as `?`, so nobody can open the cash drawer or cut the paper with a crafted name. Only `raw` skips this.
- **Problems fail instead of printing wrong.** Barcodes with bad characters or check digits, and QR codes or images that
  do not fit the paper, are refused and add nothing to the ticket. Code 39, ITF and Codabar are the exception on width:
  it depends on the printer, so it is not checked.

## Good to know

- `text` and `line` leave long lines to the printer. Use `wrapped` or `row` to break them between words.
- A character the code page lacks prints as `?`. That includes accents typed as two characters (`e` + `´`): compose the
  text to NFC first. The default page, PC858, has the euro sign and the letters of Spanish, Catalan, Galician, Basque,
  French, German and Portuguese.
- If accents come out as Chinese characters, set `cancel_kanji: true`. If they come out as other letters, your printer
  numbers its code pages differently: set `table` to the number in its manual.
- Printers that cannot draw QR codes themselves ignore `qr`.

## Status

Tested against the bytes of python-escpos 3.1 and on a simulated printer, **not yet on a real one**. If you try it on yours,
please open an issue with the model and what came out.

## License

[MIT](LICENSE)
