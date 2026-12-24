PYTHON   ?= python3
ASSETS   ?= ../src/assets
OTF      = TerrarumSansBitmap.otf
OTF_NOCOLOUR = TerrarumSansBitmap-NoColour.otf
WOFF2    = TerrarumSansBitmap.woff2

OTF_DEPS = $(wildcard $(ASSETS)/*.tga) build_font.py font_builder.py glyph_parser.py \
           bitmap_tracer.py tga_reader.py keming_machine.py hangul.py sheet_config.py \
           opentype_features.py

all: $(OTF) $(OTF_NOCOLOUR) $(WOFF2)

$(OTF): $(OTF_DEPS)
	$(PYTHON) build_font.py $(ASSETS) -o $@

$(OTF_NOCOLOUR): $(OTF_DEPS)
	$(PYTHON) build_font.py $(ASSETS) -o $@ --no-colour

$(WOFF2): $(OTF) otf2woff2.py
	$(PYTHON) otf2woff2.py $< $@

clean:
	rm -f $(OTF) $(OTF_NOCOLOUR) $(WOFF2)

.PHONY: all clean
