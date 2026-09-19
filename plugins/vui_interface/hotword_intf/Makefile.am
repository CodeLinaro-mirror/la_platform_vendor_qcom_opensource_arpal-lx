pkgconfigdir = $(libdir)/pkgconfig
pkgconfig_DATA = hotword_intf.pc
EXTRA_DIST = $(pkgconfig_DATA)

AM_CPPFLAGS := @SPFHEADER_CFLAGS@
AM_CPPFLAGS += -I$(top_srcdir)/api/vui-interface
AM_CPPFLAGS += @KVH2XML_CFLAGS@
AM_CPPFLAGS += @PALHEADERS_CFLAGS@

AM_CPPFLAGS += -I$(top_srcdir)/hotword_intf/inc

hotword_intf_sources = $(top_srcdir)/hotword_intf/src/HotwordVA.cpp

library_includedir = $(includedir)/hotword_intf

lib_LTLIBRARIES     = libhotword_intf.la
libhotword_intf_la_SOURCES   = $(hotword_intf_sources)
libhotword_intf_la_LIBADD    = -lexpat

libhotword_intf_la_CPPFLAGS := $(AM_CPPFLAGS)
libhotword_intf_la_CPPFLAGS += -std=c++14
#libhotword_intf_la_LDFLAGS = -shared -avoid-version
libhotword_intf_la_LDFLAGS  = -version-info 0:0:0 -no-undefined
libhotword_intf_la_CPPFLAGS += -DACD_SM_FILEPATH=\"/etc/models/acd/\"
libhotword_intf_la_CPPFLAGS += -D__unused=__attribute__\(\(__unused__\)\) -DLINUX_ENABLED

if USE_SYSLOG
libhotword_intf_la_CPPFLAGS += -DPAL_USE_SYSLOG
endif

if USE_GLIB
libhotword_intf_la_LIBADD   += @GLIB_LIBS@
libhotword_intf_la_CPPFLAGS += $(GLIB_CFLAGS) -include glib.h
endif

if CUTILS_SUPPORTED
libhotword_intf_la_LIBADD += -lcutils
endif

if BUILDSYSTEM_OPENWRT
libhotword_intf_la_LIBADD += -lglib-2.0
endif
