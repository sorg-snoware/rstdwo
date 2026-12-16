# Chapters 1–5: General

Information technology — Programming languages — Rust coding rules

## 1 Scope

This document specifies coding rules for the programming language Rust, covering identifier naming, formatting and comments, data types, expressions and flow control, functions, generics and traits, error handling, modules, macros, and safety-related coding rules.

This document applies to the design, development and testing of Rust programs.

## 2 Normative references

This document contains no normative references.

## 3 Terms and definitions

The following terms and definitions apply to this document.

package

The basic unit for project construction and management.

crate

The smallest unit of code that the Rust compiler processes at one time.

NOTE: A crate is part of a package and can be compiled into an executable file or a library file.

module

A code-organization unit within a crate, used to build an independent namespace, encapsulate related functionality and control visibility.

generics

An abstract type placeholder used to reuse code across different types.

trait

An abstract interface used to define behaviour shared by types.

NOTE: A trait contains method signatures, associated types or constants.

enum

A data type used to define a set of mutually exclusive members and the heterogeneous data those members can carry.

item

The basic unit of a crate.

NOTE: Items include modules, functions, structs, enums, constants, traits, type aliases and other elements.

ownership

A semantic mechanism describing the unique ownership relationship between a variable and the resource it occupies.

NOTE: When the owner leaves its scope, the resource is released.

borrowing

A semantic mechanism for accessing data through a reference without taking ownership of it.

NOTE: Borrowing is divided into immutable borrowing and mutable borrowing. An immutable borrow allows data to be read but not modified; a mutable borrow allows data to be both read and modified.

interior mutability

<!-- PDF page 10 -->

A mechanism that allows internal data to be modified through an immutable reference.

## 4 Abbreviations

The following abbreviations apply to this document.

ABI — Application Binary Interface

API — Application Programming Interface

FFI — Foreign Function Interface

POSIX — Portable Operating System Interface

RAII — Resource Acquisition Is Initialization

## 5 Conventions

To facilitate understanding and use of this document, positive and negative examples are introduced. A positive example demonstrates compliant practice and provides a correct coding method. A negative example presents a typical erroneous practice that violates a rule and is prone to problems; it shall not be used. The recommended runtime environment for the examples in this document is a recent version of Rust together with recent third-party libraries. For ease of use, each rule is left-aligned and set in bold.
