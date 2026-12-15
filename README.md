# Hi, I'm Rusty 👋

I work on the security side of things. Most days that means building and looking after infrastructure, writing the odd tool to make it safer, and occasionally pulling something apart to see how it could go wrong, so that it doesn't.

I also run **[infamous / defensive security](https://infamous.is)**, a small business that helps organisations keep their IT and security in good shape without needing a team of their own. If that sounds useful, everything you need is on [infamous.is](https://infamous.is). If not, no worries: this page is mostly about the code.

## How I like to work

- **Get the basics right, then keep them right.** Prompt patching, sensible access, strong sign-in and backups that have actually been restored. Most problems start where one of these was skipped.
- **Follow the standards.** Where there's a recognised way of doing something, from groups such as OWASP, the NCSC, NIST or CIS, I'd rather use it than invent my own, so anyone can check the work.
- **Layer the defences.** No single control is perfect, so I use several that fail for different reasons, and make sure I'd notice if one gave way. That's defence in depth.
- **Keep it simple and self-hosted where it makes sense.** Open source, offline-capable and easy to rebuild beats clever and fragile.

## A few things I've made

| Project | What it is |
| :--- | :--- |
| [tagsha](https://github.com/infamousrusty/tagsha) | Looks up the exact SHA behind a container image tag, so you can stop trusting `latest`. |
| [IaC](https://github.com/infamousrusty/IaC) | My homelab, written down as code so it can be rebuilt from scratch. |
| [tree-amigos](https://github.com/infamousrusty/tree-amigos) | A plant tracker for the garden, because not everything has to be about security. |

I mostly write Go, Rust, TypeScript, Python and shell, and spend a lot of time around Linux, containers and infrastructure as code.

## Getting in touch

- **Questions or ideas about a project:** open an issue on that repository.
- **Found a security problem?** Please don't open a public issue. Report it privately from the repository's **Security** tab instead. There's more detail in my [security policy](https://github.com/infamousrusty/infamousrusty/blob/main/.github/SECURITY.md).
- **Business enquiries:** [infamous.is](https://infamous.is).

If something here has been useful to you, [sponsoring](https://github.com/sponsors/infamousrusty) or a [Ko-fi](https://ko-fi.com/infamousrusty) helps keep the lab running. It's entirely optional and always appreciated.

<!-- Thanks for reading the source. Be kind, and patch often. -->
