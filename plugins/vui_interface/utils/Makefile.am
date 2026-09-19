pkgconfigdir = $(libdir)/pkgconfig
pkgconfig_DATA = vui_interface_utils.pc
EXTRA_DIST = $(pkgconfig_DATA)

h_sources = $(top_srcdir)/utils/inc/VUIInterfaceUtils.h

AM_CPPFLAGS := -I$(top_srcdir)/utils/src/
AM_CPPFLAGS += -I$(top_srcdir)/utils/inc/
AM_CPPFLAGS += -I$(top_srcdir)/api/vui-interface
AM_CPPFLAGS += @PALHEADERS_CFLAGS@
AM_CPPFLAGS += @AUDIOLISTEN_CFLAGS@

library_include_HEADERS = $(h_sources)
library_includedir = $(includedir)/vui_interface_utils

AM_CPPFLAGS += -D__unused=__attribute__\(\(__unused__\)\)

c_sources := $(top_srcdir)/utils/src/VUIInterfaceUtils.cpp

lib_LTLIBRARIES = libvuiinterface_utils.la
libvuiinterface_utils_la_SOURCES = $(c_sources)
libvuiinterface_utils_la_CPPFLAGS = $(AM_CPPFLAGS)
libvuiinterface_utils_la_LIBADD =
#libvuiinterface_utils_la_LDFLAGS = -shared -avoid-version
libvuiinterface_utils_la_LDFLAGS = -version-info 0:0:0 -no-undefined

if USE_SYSLOG
libvuiinterface_utils_la_CPPFLAGS += -DVUI_USE_SYSLOG
endif

if USE_GLIB
libvuiinterface_utils_la_LIBADD   += $(GLIB_LIBS)
libvuiinterface_utils_la_CPPFLAGS += $(GLIB_CFLAGS) -include glib.h
endif

if CUTILS_SUPPORTED
libvuiinterface_utils_la_LIBADD  += -lcutils
endif

if USE_G_STR_FUNC
libvuiinterface_utils_la_CPPFLAGS += -Dstrlcpy=g_strlcpy -Dstrlcat=g_strlcat
endif
