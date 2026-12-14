
Hi Andrei,

I have reviewed your patch, and I found it useful and very interesting!

The configuration I used for the review:
- Current master: fc2e4dcafc4352e7ac841c846428d58473bff47b
- OS: Kali GNU/Linux Rolling (2026.2)
- Environment: WSL 2.7.10.0 (Windows 10.0.19045.5487), kernel 6.18.33.2-microsoft-standard-WSL2
- Compiler: GCC 15.3.0 (Debian 15.3.0-2)
- Hardware: Ryzen 7 5800U laptop, 16 GB DDR4 RAM
- Tests were run under UBSan and ASan.

The patch applied successfully.
All regression tests passed.
All TAP tests passed.

I did not encounter any unexpected or undefined behavior, nor did I find any bugs.
The coding style and formatting are consistent with PostgreSQL conventions.

I also performed performance testing and obtained the following results:
- With a high number of unpacking operations, I was able to achieve up to a 20% performance improvement in some individual tests. In general, the improvement was smaller.
- With a low number of unpacking operations, a slight performance regression was observed in several test runs.

This is an interesting patch, and I would be glad to see more of your work in this area!

Best regards,
Nikita Rusanovskii