# Contributing to CommonsHome

Thank you for your interest in contributing to CommonsHome.

CommonsHome is an open-source, modular AI platform focused on home staging, spatial intelligence, real estate marketing automation, and listing performance optimization. The project is community-driven and designed to evolve through transparent collaboration and shared infrastructure.

We welcome contributions from:

- Developers
- Designers
- Real estate professionals
- Photographers
- AI researchers
- Data scientists
- Accessibility advocates
- Documentation contributors

---

# Ways to Contribute

You can contribute in many ways, including:

- Improving AI models and staging systems
- Building new plugins or integrations
- Expanding furniture asset libraries
- Improving documentation
- Enhancing accessibility and UX
- Fixing bugs and performance issues
- Creating testing datasets
- Improving analytics and market intelligence modules
- Developing visualization and rendering tools

---

# Development Philosophy

CommonsHome is built around several core principles:

- Modular architecture
- Open standards
- Transparent workflows
- Community extensibility
- Privacy-aware design
- AGPL-compatible ecosystem growth

Contributors are encouraged to keep systems decoupled, composable, and reusable whenever possible.

---

# Repository Structure

```text
/core
/modules
/plugins
/services
/models
/assets
/docs
/examples
/tests
```

Example modular areas include:

- Vision & Perception
- Spatial Intelligence
- Layout & Staging
- Rendering & Visualization
- Marketing & Content
- Market Intelligence
- Analytics & Feedback
- Risk & Compliance

---

# Contribution Workflow

## 1. Fork the Repository

Create your own fork of CommonsHome and clone it locally.

## 2. Create a Feature Branch

Use descriptive branch names.

Example:

```text
feature/spatial-lighting-engine
fix/scene-consistency-bug
docs/plugin-api-update
```

## 3. Make Changes

Keep commits focused and modular.

Recommended practices:

- Keep services decoupled
- Avoid introducing hard dependencies
- Maintain backward compatibility where possible
- Document APIs and schemas clearly
- Include tests for new functionality

## 4. Run Tests

Before submitting changes:

- Run unit tests
- Run integration tests
- Validate module interoperability
- Check formatting and linting

## 5. Submit a Pull Request

Your pull request should include:

- Clear summary of changes
- Reason for the change
- Screenshots or examples if applicable
- Any schema or API changes
- Documentation updates when needed

---

# Coding Standards

## General Guidelines

- Prefer readability over cleverness
- Write modular and reusable code
- Avoid tightly coupled services
- Keep APIs stable and versioned
- Use descriptive naming conventions

## AI & Model Contributions

When contributing AI systems:

- Document datasets used
- Explain model assumptions
- Describe inference requirements
- Include reproducibility instructions where possible

---

# Plugin Development

CommonsHome supports a plugin-first architecture.

Plugins may include:

- Custom staging engines
- Furniture asset packs
- Rendering systems
- Analytics providers
- AI recommendation modules
- Market intelligence integrations

Plugins should avoid proprietary lock-in and remain interoperable with the core platform.

---

# Documentation Contributions

Documentation is critical to the project.

Helpful contributions include:

- API documentation
- Architecture diagrams
- Tutorials
- Setup guides
- Accessibility improvements
- Developer onboarding content

---

# Accessibility Goals

CommonsHome aims to remain accessible and usable for a broad range of users.

Contributors should consider:

- Keyboard navigation
- Screen reader compatibility
- Mobile responsiveness
- Low-bandwidth usage
- Clear language and workflows

---

# Community Expectations

Please contribute respectfully and constructively.

We encourage:

- Collaborative problem solving
- Open technical discussion
- Clear documentation
- Respectful feedback
- Long-term maintainability

---

# Roadmap Areas

Major development areas include:

- AI staging systems
- Spatial reconstruction
- AR visualization
- Market intelligence
- Buyer psychology modeling
- Listing analytics
- Insurance and risk visualization
- Sustainability scoring
- Plugin ecosystem expansion

---

## License & Notice Requirements

CommonsHome is released under the **GNU Affero General Public License v3.0 or later (AGPL-3.0+)**.   
By contributing to this project, you agree that your contributions will also be released under this license.

Please note the following:

- All contributions must comply with the **AGPL-3.0+** terms.  
- Under **Section 7** of the license, all redistributions, forks, and derivative works must preserve attribution to:  
  **Roxanne Ardary** and **[roxanneardary.com](https://www.roxanneardary.com/)**.  
- CommonsHome specifications are free to use with attribution. A Specification Branding License can be negotiated upon request.
- The project's **notice.md** file tracks attribution requirements and contributor acknowledgments.   
  Any update that adds new contributors or modifies attribution should also update `notice.md`. 
- When submitting a pull request, ensure that any new files maintain the attribution headers where applicable.
- Network-deployed versions of this software must also remain fully AGPL-3.0+ compliant, including exposure of source code modifications when applicable under the license.

For full legal details, please refer to the AGPL-3.0+ license and the project's `notice.md` file.

---

**Open Arsenal Hub**  
[https://gitlab.com/Roxanne_Ardary/open-arsenal-specs](https://gitlab.com/Roxanne_Ardary/open-arsenal-specs)