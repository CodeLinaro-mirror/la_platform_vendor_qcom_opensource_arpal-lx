pkgconfigdir = $(libdir)/pkgconfig
pkgconfig_DATA = sva_interface.pc
EXTRA_DIST = $(pkgconfig_DATA)

h_sources = $(top_srcdir)/sva_intf/inc/SVAInterface.h

library_include_HEADERS = $(h_sources)
library_includedir = $(includedir)/sva_interface

AM_CPPFLAGS := @SPFHEADER_CFLAGS@
AM_CPPFLAGS += -I$(top_srcdir)/api/vui-interface
AM_CPPFLAGS += @KVH2XML_CFLAGS@
AM_CPPFLAGS += @PALHEADERS_CFLAGS@
AM_CPPFLAGS += -D__unused=__attribute__\(\(__unused__\)\)
AM_CPPFLAGS += -I $(top_srcdir)/sva_intf/src/
AM_CPPFLAGS += -I $(top_srcdir)/sva_intf/inc/
AM_CPPFLAGS += -I $(top_srcdir)/utils/inc/

c_sources := $(top_srcdir)/sva_intf/src/SVAInterface.cpp

lib_LTLIBRARIES =  libsva_intf.la
libsva_intf_la_SOURCES = $(c_sources)
libsva_intf_la_CPPFLAGS = $(AM_CPPFLAGS)
libsva_intf_la_CPPFLAGS += @AUDIOLISTEN_CFLAGS@
#libsva_intf_la_LDFLAGS = -shared -avoid-version
libsva_intf_la_LIBADD = -lar-osal $(top_builddir)/utils/libvuiinterface_utils.la

if USE_SYSLOG
libsva_intf_la_CPPFLAGS += -DVUI_USE_SYSLOG
endif

if USE_GLIB
libsva_intf_la_LIBADD   += $(GLIB_LIBS)
libsva_intf_la_CPPFLAGS += $(GLIB_CFLAGS) -include glib.h
endif

if CUTILS_SUPPORTED
libsva_intf_la_LIBADD   += -lcutils
endif

libsva_intf_la_LDFLAGS          = -version-info 0:0:0 -no-undefined
