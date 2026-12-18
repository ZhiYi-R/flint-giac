# -*- mode: python; coding: utf-8 -*-
"""KhiCAS / Giac pruned 40-file CAS core (HP39GII fork) standalone SCons build."""

import os

EnsureSConsVersion(4, 0)
EnsurePythonVersion(3, 10)

vars = Variables(None, ARGUMENTS)
vars.AddVariables(
    ("tommath_dir", "Path to LibTomMath headers", "../LibTomMath"),
    ("arm_prefix", "ARM bare-metal toolchain prefix", "arm-none-eabi-"),
    ("build_dir", "Output directory for build artifacts", "build"),
    BoolVariable("V", "Verbose command output", False),
)

seed = Environment(tools=[], variables=vars)
Help(vars.GenerateHelpText(seed))

TOMMATH_DIR = os.path.abspath(str(seed["tommath_dir"]))
ARM_PREFIX = str(seed["arm_prefix"])
BUILD_DIR = str(seed["build_dir"]).rstrip("/\\") or "build"
VERBOSE = bool(seed["V"])

os.makedirs(BUILD_DIR, exist_ok=True)
SConsignFile(os.path.join(BUILD_DIR, ".sconsign"))
Decider("MD5-timestamp")

inherited_env = {
    k: v
    for k, v in os.environ.items()
    if k in ("PATH", "HOME", "USER", "TMPDIR", "TEMP", "TMP")
}

env = Environment(
    ENV=inherited_env,
    tools=["default"],
    CC=f"{ARM_PREFIX}gcc",
    CXX=f"{ARM_PREFIX}g++",
    AR=f"{ARM_PREFIX}gcc-ar",
    RANLIB=f"{ARM_PREFIX}gcc-ranlib",
)
env["ARFLAGS"] = ["rcs"]
env.Append(
    CPPDEFINES=["HP39", "KHICAS", "HAVE_CONFIG_H"],
    CCFLAGS=[
        "-Os",
        "-mtune=arm926ej-s",
        "-mcpu=arm926ej-s",
        "-mlittle-endian",
        "-mfloat-abi=soft",
        "-mthumb",
        "-mthumb-interwork",
        "--specs=nano.specs",
        "-fno-strict-aliasing",
        "-ffunction-sections",
        "-fdata-sections",
        "-Wno-psabi",
        "-w",
        "-isystem", TOMMATH_DIR,
        "-isystem", Dir("#").abspath,
    ],
    CXXFLAGS=[
        "-std=c++11",
        "-fpermissive",
        "-fno-use-cxa-atexit",
        "-fno-rtti",
        "-fno-exceptions",
    ],
)

if not VERBOSE:
    env["CXXCOMSTR"] = "  [CXX]     $TARGET"
    env["ARCOMSTR"] = "  [AR]      $TARGET"
    env["RANLIBCOMSTR"] = "  [RANLIB]  $TARGET"

GIAC_CAS_FILES = [
    "symbolic.cc", "unary.cc", "identificateur.cc", "index.cc", "tinymt32.cc",
    "gen.cc", "vecteur.cc", "gausspol.cc", "sym2poly.cc", "modpoly.cc",
    "subst.cc", "global.cc", "input_lexer.cc", "input_parser.cc", "threaded.cc",
    "maple.cc", "ti89.cc", "moyal.cc", "misc.cc", "permu.cc",
    "desolve.cc", "modfactor.cc", "ezgcd.cc", "derive.cc", "solve.cc",
    "intg.cc", "intgab.cc", "risch.cc", "lin.cc", "series.cc",
    "sparse.cc", "csturm.cc", "ifactor.cc", "alg_ext.cc", "gauss.cc",
    "plot.cc", "rpn.cc", "prog.cc", "usual.cc", "first.cc",
]

objs = [
    env.Object(target=f"#/{BUILD_DIR}/obj/{os.path.splitext(src)[0]}.o", source=File(f"#/{src}"))[0]
    for src in GIAC_CAS_FILES
]
lib = env.StaticLibrary(target=f"#/{BUILD_DIR}/libgiac_cas.a", source=objs)[0]
Default(lib)
