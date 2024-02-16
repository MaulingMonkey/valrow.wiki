# The Basics

### <code>struct S { pub a: [u32], pub b: [u32] }</code>

* Ideal "by-value borrow" is <code>[valrow]::[Valrow]\<\'s, S\></code> as stands ✔️
* Maybe in scope for <code>#[derive([valrow]::[Borrowable])]</code>
* <code>[valrow]::[ValrowMut]\<S\></code> would gains nothing but making `a` and `b` individually modifiable, which would be a footgun as the values are destined to be discarded.



# Indirect Interior Mutability

### <code>struct S { pub a: [Arc]\<[u32]\>, pub b: [ABox]\<[u32]\> }</code>

Ideal "by-value borrow"s:
* <code>struct S_exclusive\<\'s\> { pub a: [valrow]::[Valrow]\<[Arc]\<[u32]\>\>, pub b: \&\'s mut [u32] }</code>
* <code>struct S_shared   \<\'s\> { pub a: [valrow]::[Valrow]\<[Arc]\<[u32]\>\>, pub b: \&\'s     [u32] }</code> - or just <code>[Valrow]\<S\></code>?
* *could* [`Deref`] back into `&S`

Adding a <code>[Vec]\<[u32]\></code> would break ABI but encourage:
* <code>struct S_exclusive\<\'s\> { ..., pub c: \&\'s mut \[[u32]\] }</code>
* <code>struct S_shared   \<\'s\> { ..., pub c: \&\'s     \[[u32]\] }</code>



# Direct Interior Mutability

The ideal "by-value borrow" is something that [`Deref`]s into something *other than* `S`, and can't [`Deref`] back into `S`.  <code>[Into]\<S\></code> *might* be an option.  <code>[valrow]::[ValrowMut]</code> / [`DerefMut`] would encourage modifying a discardable field value, which is lame / to be avoided.

### <code>struct S { pub a: [Cell]\<[u32]\>, pub b: [u32] }</code> <br> <code>struct S { pub a: [AtomicU32], pub b: [u32] }</code>

* <code>struct S_partial  { pub b: [u32] }</code> - unusable field discarded
* <code>struct S_copied   { pub a: [u32], pub b: [u32] }</code> - ❌ freezes `a` at possibly stale value (other regular borrows might exist)
* <code>struct S_mixed    { pub a: &[Cell]\<[u32]\>, pub b: [u32] }</code> - mix of by-reference and by-value captures
* <code>struct S_padded   { _a: Opaque\<[u32]\>, pub b: [u32] }</code> - ABI compatible but supressed (only works if <code>Field: [Copy]</code>)



### <code>struct S { pub a: [RefCell]\<[u32]\>, pub b: [u32] }</code> <br> <code>struct S { pub a: [Mutex]\<[u32]\>, pub b: [u32] }</code> <br> <code>struct S { pub a: [RwLock]\<[u32]\>, pub b: [u32] }</code>
* Ideal "by-value borrow" [`Deref`]s into something other than `S`.
    * <code>struct S_partial  { pub b: [u32] }</code> - unusable field discarded
    * <code>struct S_copied   { pub a: [u32], pub b: [u32] }</code> - ❌ freezes `a` at possibly stale value, panic hazard
    * <code>struct S_mixed    { pub a: &[RefCell]\<[u32]\>, pub b: [u32] }</code> - mix of by-reference and by-value captures
    * <code>struct S_padded   { _a: ???, pub b: [u32] }</code> - ❌ can't sanely specify `_a`'s layout while remaining <code>[Copy]</code>.
* Anything which *may* convert <code>[Into]\<S\></code> would require a <code>cell.[borrow]\(\).[clone]\(\)</code> which is a panic hazard.



[valrow]:      https://docs.rs/valrow/0.0.0-2024-02-13/valrow/
[Borrowable]:  https://docs.rs/valrow/0.0.0-2024-02-13/valrow/trait.Borrowable.html
[Valrow]:      https://docs.rs/valrow/0.0.0-2024-02-13/valrow/struct.Valrow.html
[ValrowMut]:   https://docs.rs/valrow/0.0.0-2024-02-13/valrow/struct.ValrowMut.html

[ABox]:        https://docs.rs/ialloc/0.0.0-2023-05-28/ialloc/boxed/struct.ABox.html
[Arc]:         https://doc.rust-lang.org/std/sync/struct.Arc.html
[AtomicU32]:   https://doc.rust-lang.org/std/sync/atomic/struct.AtomicU32.html
[borrow]:      https://doc.rust-lang.org/std/cell/struct.RefCell.html#method.borrow
[Cell]:        https://doc.rust-lang.org/std/cell/struct.Cell.html
[Clone]:       https://doc.rust-lang.org/std/clone/trait.Clone.html
[clone]:       https://doc.rust-lang.org/std/clone/trait.Clone.html#tymethod.clone
[Copy]:        https://doc.rust-lang.org/std/marker/trait.Copy.html
[Deref]:       https://doc.rust-lang.org/std/ops/trait.Deref.html
[`Deref`]:     https://doc.rust-lang.org/std/ops/trait.Deref.html
[DerefMut]:    https://doc.rust-lang.org/std/ops/trait.DerefMut.html
[`DerefMut`]:  https://doc.rust-lang.org/std/ops/trait.DerefMut.html
[Into]:        https://doc.rust-lang.org/std/convert/trait.Into.html
[Mutex]:       https://doc.rust-lang.org/std/sync/struct.Mutex.html
[RefCell]:     https://doc.rust-lang.org/std/cell/struct.RefCell.html
[RwLock]:      https://doc.rust-lang.org/std/sync/struct.RwLock.html
[u32]:         https://doc.rust-lang.org/std/primitive.u32.html
[Vec]:         https://doc.rust-lang.org/std/vec/struct.Vec.html
