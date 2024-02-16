| field          | → | exclusive   | shared             | `S` | `&S` | Notes |
|:--------------:|:-:|:-----------:|:------------------:|:---:|:--:|:---------------|
| `*`            |✔️|             | `Opaque`           | ❌ | ❌ | layout (≈ dropped field)
| `u32`          |✔️|             | `u32`              | ✔️ | ✔️ | transmute
| `()`           |✔️| `ValrowMut<()>` | `Valrow<()>`   | ✔️ | ✔️ | transmute
| `Box<u32>`     |✔️| `&mut u32`  | `&u32`             | ✔️ | ⚠️ | unique
| `ABox<u32>`    |✔️| `&mut u32`  | `&u32`             | ✔️ | ✔️ | transmute
| `Arc<u32>`     |✔️|             | `Valrow<Arc<u32>>` | ✔️ | ✔️ | transmute
| `Rc<u32>`      |✔️|             | `Valrow<Rc<u32>>`  | ✔️ | ✔️ | transmute
| `Vec<u32>`     |✔️| `&mut [u32]`| `&[u32]`           | ✔️ | ❌ | layout (missing capacity)
| `AVec<u32>`    |✔️| `&mut [u32]`| `&[u32]`           | ✔️ | ❌ | layout (missing capacity)
| `ABox<[u32]>`  |✔️| `&mut [u32]`| `&[u32]`           | ✔️ | ✔️ | transmute
| **Mutable**    |
| `Cell<u32>`    |✔️|             | `&Cell<u32>`       | ⚠️ | ❌ | indirect `.get().clone()`
| `Cell<u32>`    |⚠️|      ❌     | `u32`              | ✔️ | ❌ | mutable
| `RefCell<u32>` |✔️|             | `&RefCell<u32>`    | ❌ | ❌ | indirect `.borrow().clone()`
| `RefCell<u32>` |❌|      ❌     | `u32`              | ✔️ | ❌ | mutable
| `AtomicU32`    |✔️|             | `&AtomicU32`       | ✔️ | ❌ | indirect
| `AtomicU32`    |✔️|      ❌     | `u32`              | ✔️ | ❌ | mutable
| `Mutex<u32>`   |✔️|             | `&Mutex<u32>`      | ❌ | ❌ | indirect
| `Mutex<u32>`   |❌|      ❌     | `u32`              | ✔️ | ❌ | mutable
| `RwLock<u32>`  |✔️|             | `&RwLock<u32>`     | ❌ | ❌ | indirect
| `RwLock<u32>`  |❌|      ❌     | `u32`              | ✔️ | ❌ | mutable

<table><th>Legend<th>Description
<tr><th>field<td><code>struct</code> field to borrow
<tr><th>→<td>field to "valrow" borrow caveats<br>✔️ infallible<br>⚠️ preconditions<br>❌ fallible
<tr><th>exclusive<td>Wider API of an exclusive borrow, if any.<br>❌ could store stale data<br><code> </code> ≈ same as shared
<tr><th>shared<td>Narrower API of a shared borrow / <code>Valrow</code>.
<tr><th><code>S</code><td><code>impl Into&lt;S&gt; for Shared</code> (via <code>S::clone(shared)</code>)<br>✔️ infallible<br>⚠️ preconditions<br>❌ fallible
<tr><th><code>&S</code><td>
  <code>impl Deref for Shared&lt;'_&gt; { type Target = S; fn deref(&amp;self) -> &amp;S { ... } }</code>
  <br><code>impl AsRef&lt;S&gt; for Shared&lt;'_&gt; { fn as_ref(&amp;self) -> &amp;S { ... } }</code>
  <br><code>impl<'s> Into&lt;&amp's S&gt; for Shared&lt;'s&gt; { fn into(&amp;self) -> &amp;'s S { ... } }</code>
  <br>✔️ implementable
  <br>❌ unsound to implement
<tr><th>Notes<td><dl>
  <dt>transmute<dd>same-ABI copies throughout
  <dt>unique<dd>Unique-pointer aliasing concerns
  <dt>layout<dd>Value-borrowed equivalents have mismatched or un-matchable <code>#[repr(Rust)]</code> layouts.
  <dt>indirect<dd>"Value-borrowed" fields are actually references, can't transmute to original type
  <dt>mutable<dd>Cannot transmute from immutable → mutable referenced data
</table>
