# Statically linked GHDL frontend.  Replaces ENABLE_GHDL of the old Makefile.
#
# lib/            ghdl-yosys-plugin sources
# YOSYS_GHDL_DIR  GHDL install prefix: include/ghdl/synth.h, lib/libghdl.a and
#                 lib/libghdl.link (extra libraries, i.e. the Ada runtime)
file(STRINGS ${YOSYS_GHDL_DIR}/lib/libghdl.link ghdl_link_libs)

yosys_pass(ghdl
	lib/src/ghdl.cc
	DEFINITIONS
		YOSYS_ENABLE_GHDL
	INCLUDE_DIRS
		${YOSYS_GHDL_DIR}/include
	LIBRARIES
		${YOSYS_GHDL_DIR}/lib/libghdl.a
		${ghdl_link_libs}
	REQUIRES
		vhdl_rename
)

yosys_pass(vhdl_rename
	lib/src/ghdl_rename.cc
)

yosys_backend(vhdl
	lib/src/vhdl_backend.cc
	lib/src/vhdl_backend.h
	REQUIRES
		bmuxmap
		demuxmap
		clean_zerowidth
)
