# SPDX-License-Identifier: AGPL-3.0-or-later OR Apache-2.0
#
# Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.
#
# 认知子仓用户态构建入口
#
# 内核侧的认知循环已移出本子仓（§2.6），这里只剩两个用户态模块：
# thinkdual（评分与策略）与 cogflow（三相循环）。cogflow 已经把
# thinkdual 作为子目录纳入构建，并由它安装两个可执行文件与两个测试，
# 因此入口只声明 cogflow，避免同一个 td 静态库在两次 configure 里
# 重名。单独构建 thinkdual 仍走它自己的 CMakeLists.txt。

cmake_minimum_required(VERSION 3.20)
project(airy_cognition VERSION 0.1.1 LANGUAGES C)

add_subdirectory(flow)
