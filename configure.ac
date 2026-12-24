#                                               -*- Autoconf -*-
# Process this file with autoconf to produce a configure script.

AC_PREREQ(2.61)
AC_INIT(sequence, 1.2.2, minfrin@sharp.fm)
AM_INIT_AUTOMAKE([dist-bzip2])
AC_CONFIG_FILES([Makefile sequence.spec])
AC_CONFIG_SRCDIR([sequence.c])
AC_CONFIG_HEADERS([config.h])

# Checks for programs.
AC_PROG_CC


# Checks for typedefs, structures, and compiler characteristics.
AC_USE_SYSTEM_EXTENSIONS
AC_TYPE_PID_T
AC_TYPE_SIZE_T

# Checks for library functions.
AC_FUNC_MALLOC
AC_CHECK_FUNCS([getopt])
AC_CHECK_FUNCS([closedir opendir readdir])

AC_OUTPUT

