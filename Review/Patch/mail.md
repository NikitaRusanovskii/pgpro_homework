Hi Andrew,

I have reviewed your v2 patchset (Message-ID: 9f316d3d-de1e-4f05-8653-19acd69126a5@gmail.com), and I found it useful and very interesting!

The configuration I used for the review:
- Current master: 63ff11a408febbc7c8a835bddbb2af2d07cac8f0
- OS: Kali GNU/Linux Rolling (2026.2)
- Environment: WSL 2.7.10.0 (Windows 10.0.19045.5487), kernel `6.18.33.2-microsoft-standard-WSL2`
- Compiler: GCC 15.3.0 (`Debian 15.3.0-2`)
- Hardware: Ryzen 7 5800U laptop, 16 GB DDR4 RAM
- Tests were run under UBSan and ASan.

The patch applied successfully.
All regression tests passed.
All TAP tests passed.

I did not encounter any undefined or unexpected behavior, nor did I find any bugs.
The coding style and formatting are consistent with PostgreSQL conventions.

I also performed load testing and obtained the following results:
- With a high number of unpacking operations, I was able to achieve up to a 20% performance improvement in some individual tests. In general, the gains were smaller.
- With a low number of unpacking operations, a slight performance regression was observed in several test runs.

I am attaching the scripts I used for load testing. I don't think they cover every possible scenario, but I believe they could potentially be useful if further developed.

This is an interesting patch, and I would be glad to see more of your work in this area!

Best regards,  
Nikita Rusanovskii