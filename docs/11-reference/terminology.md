# GAD terminology atlas

A working glossary for the product, industrial domain, platform architecture, startup strategy, venture capital and go-to-market. Definitions are written in the context of GAD rather than as generic dictionary entries.

**Status convention:** terms explain the domain; they do not imply that GAD already implements the capability.

## 1. Product and platform strategy

| Term | Meaning in GAD |
|---|---|
| Product-to-production platform | A platform connecting product intent, engineering, suppliers, tooling, manufacturing and operational feedback. |
| Coordination layer | The layer that connects work, decisions, data and handoffs across otherwise separate systems and organisations. |
| Intelligence layer | Capabilities that interpret shared context, identify relationships, analyse scenarios and assist decisions. |
| System of record | The authoritative system where a particular class of data is maintained. GAD may link to several systems of record rather than replacing them. |
| System of engagement | The interface through which people collaborate with information and workflows. |
| Digital thread | Traceable connections among a product's requirements, design, engineering, manufacturing, quality and lifecycle information. |
| Digital twin | A digital representation of a physical asset or process, often updated with operational data. A digital thread and a digital twin are related but not identical. |
| Product lifecycle | The stages and activities a product passes through, from concept and design to production, service and retirement. |
| Interoperability | The ability of different systems and organisations to exchange and meaningfully use information. |
| Orchestration | Coordinating tasks, agents, people and systems in a defined workflow. |
| Data fabric | An architectural approach to connecting and governing distributed data. It is not automatically a single database. |
| Semantic layer | A consistent meaning and relationship model for data across different systems. |
| Context graph | A graph connecting entities such as products, requirements, revisions, suppliers, machines, decisions and evidence. |
| Network effects | Value that may increase as more relevant participants join and contribute. This must be demonstrated; it is not guaranteed by calling a product a platform. |
| Platform moat | A durable advantage arising from integrations, workflow position, accumulated context, network participation or switching costs. |

## 2. Industrial design and engineering

| Term | Meaning |
|---|---|
| Industrial design | The discipline shaping the form, function, usability and design intent of physical products. |
| Product engineering | Engineering work that turns product intent into a technically viable product definition. |
| CAD | Computer-Aided Design: software for creating and editing engineering geometry and product definitions. |
| Parametric CAD | CAD where geometry is controlled by dimensions, constraints, parameters and feature relationships. |
| Feature history | The sequence of modelling operations used to construct a CAD model. |
| B-rep | Boundary representation: a solid or surface model represented through faces, edges and vertices. |
| Mesh | A polygonal approximation of geometry, commonly used for visualisation, simulation or fabrication. A mesh is not automatically an editable parametric model. |
| STEP | A neutral exchange format widely used to transfer 3D product geometry and related data. |
| IGES | An older neutral format for exchanging geometry and drawings. |
| CAE | Computer-Aided Engineering: simulation and analysis tools used to evaluate engineering behaviour. |
| DFM | Design for Manufacturing: designing a product so it can be manufactured reliably and economically. |
| DFA | Design for Assembly: designing products and components to simplify assembly. |
| DFMA | Design for Manufacturing and Assembly: combined consideration of manufacturing and assembly. |
| GD&T | Geometric Dimensioning and Tolerancing: a symbolic language for defining allowable geometric variation. |
| Tolerance stack-up | Analysis of how dimensional variations across multiple features or parts accumulate in an assembly. |
| BOM | Bill of Materials: structured list of parts, materials and quantities required for a product or assembly. |
| ECO | Engineering Change Order: a controlled instruction to implement an approved engineering change. |
| ECR | Engineering Change Request: a request proposing an engineering change for evaluation. |
| PLM | Product Lifecycle Management: systems and processes governing product information and lifecycle workflows. |
| PDM | Product Data Management: controlled storage and management of engineering files, revisions and related data. |

## 3. Tooling and manufacturing

| Term | Meaning |
|---|---|
| Injection moulding | A process in which molten material, commonly thermoplastic, is injected into a mould cavity and solidifies into a part. |
| Injection mould | The tool used to form a part through injection moulding. |
| Core and cavity | The complementary mould features that form the internal and external surfaces of a moulded part. |
| Parting line | The boundary where mould halves meet and separate. |
| Parting surface | The designed surface separating mould sections. |
| Draft angle | A taper that helps a moulded part release from the mould. |
| Undercut | A geometry feature that prevents straightforward release in the primary mould-opening direction. |
| Slider / side action | A moving mould component used to form or release certain undercut features. |
| Lifter | A moving component that assists release of an undercut during mould opening or ejection. |
| Runner | The channel system carrying molten material from the injection point toward the cavity. |
| Gate | The opening through which material enters the cavity. |
| Sprue | The primary channel receiving material from the injection machine nozzle. |
| Cooling circuit | Channels that remove heat from the mould during the process. |
| Ejection system | Components that push the moulded part out of the mould. |
| Venting | Features that allow trapped air and gases to escape from the cavity. |
| Mould base | The structural plate and component system supporting the mould. |
| Cavity count | Number of part cavities formed in a mould cycle. |
| Cycle time | Time required to complete one production cycle. |
| Shrinkage | Dimensional reduction as a material cools or solidifies; depends on material and process conditions. |
| Warpage | Distortion of a part caused by non-uniform shrinkage, cooling, residual stress or other effects. |
| Moldflow analysis | Simulation of material filling and related injection moulding behaviour. |
| Die casting | A metal casting process where molten metal is forced into a reusable metal die under pressure. It has different design rules from plastic injection moulding. |
| CNC | Computer Numerical Control: automated machine control using programmed instructions. |
| CAM | Computer-Aided Manufacturing: software and workflows that prepare manufacturing operations and toolpaths. |
| Work centre | A defined production resource or group of resources where operations are performed. |
| Routing | The sequence of operations and work centres used to manufacture a product. |
| OEE | Overall Equipment Effectiveness: a measure combining availability, performance and quality. |
| Scrap rate | The proportion of output rejected and not usable as intended. |
| First-pass yield | The share of units passing a process without rework. |
| CAPA | Corrective and Preventive Action: a quality-management process for addressing causes and preventing recurrence. |

## 4. Factory and enterprise systems

| Term | Meaning |
|---|---|
| ERP | Enterprise Resource Planning: systems for business processes such as finance, procurement, inventory and orders. |
| MES | Manufacturing Execution System: systems supporting and tracking production execution on the shop floor. |
| QMS | Quality Management System: processes and software for quality planning, inspection, nonconformance and corrective action. |
| SCM | Supply Chain Management: planning and coordination of sourcing, supply, inventory and delivery. |
| MRP | Material Requirements Planning: calculating material needs from demand, inventory and production plans. |
| APS | Advanced Planning and Scheduling: planning production under capacity and scheduling constraints. |
| MRO | Maintenance, Repair and Operations: activities and supplies supporting operational assets. |
| Supplier qualification | Evaluation that a supplier meets defined capability, quality, compliance and commercial requirements. |
| RFQ | Request for Quotation: a request for suppliers to provide pricing and terms. |
| Lead time | Time between initiating a request/order and receiving the required output. |
| Capacity | The amount of work a resource can perform in a defined period. |
| Traceability | Ability to follow the history, location and relationships of a product, material, process or decision. |
| Nonconformance | Failure to meet a specified requirement. |

## 5. AI, agents and data architecture

| Term | Meaning |
|---|---|
| AI agent | A software actor that uses models and tools to pursue a bounded goal under defined permissions. |
| Agent orchestration | Coordinating multiple agents, tools and human approvals across a workflow. |
| Tool calling | A model requesting a defined external function or system action. |
| RAG | Retrieval-Augmented Generation: retrieving relevant information and supplying it to a model to ground its response. |
| Embedding | A numerical representation of content used for similarity and retrieval tasks. |
| Vector database | A database supporting similarity search over vector representations. |
| Knowledge graph | A structured network of entities and relationships, often with typed links and metadata. |
| Ontology | A formal definition of concepts, categories and relationships in a domain. |
| Event-driven architecture | An architecture where components react to recorded events rather than relying only on direct synchronous calls. |
| Event sourcing | A pattern where state changes are recorded as an ordered event history. |
| API | Application Programming Interface: a defined contract for software systems to exchange data or invoke capabilities. |
| Webhook | An HTTP callback used to notify another system when an event occurs. |
| Data contract | An explicit agreement about data structure, meaning, quality and compatibility between systems. |
| Provenance | Information about where data came from and how it was created or transformed. |
| Lineage | The history of data movement and transformation. |
| RBAC | Role-Based Access Control: permissions assigned through roles. |
| ABAC | Attribute-Based Access Control: permissions determined by attributes of users, resources and context. |
| Human-in-the-loop | A workflow where a person reviews, approves or corrects AI-assisted work. |
| Confidence | A model's or system's expressed certainty; it must not be confused with verified correctness. |
| Evaluation | Systematic measurement of model or workflow quality against defined criteria. |
| Guardrail | A rule or mechanism limiting unsafe, unauthorised or out-of-scope behaviour. |

## 6. Startup, business model and go-to-market

| Term | Meaning |
|---|---|
| ICP | Ideal Customer Profile: the type of organisation most likely to benefit and buy. |
| Buyer | The person or organisation with budget authority to purchase. |
| User | The person who uses the product; may not be the buyer. |
| Champion | An internal advocate who helps a product gain adoption. |
| Pain point | A recurring problem or friction that creates meaningful cost, risk or delay. |
| Wedge | A narrow initial use case that creates entry into a larger market or platform. |
| Beachhead market | The first focused segment where a startup aims to win repeatable adoption. |
| Design partner | An early customer who works closely with a startup to shape a product. |
| Pilot | A bounded trial to test value and feasibility in a real environment. |
| PoC | Proof of Concept: evidence that a specific technical or operational proposition can work. |
| MVP | Minimum Viable Product: the smallest product that can test a meaningful value proposition with users. |
| PMF | Product-Market Fit: evidence that a product satisfies a strong market need with repeatable demand. |
| GTM | Go-to-Market: the plan for reaching, selling to and serving a target market. |
| ACV | Annual Contract Value: annualised value of a customer contract. |
| ARR | Annual Recurring Revenue: annualised recurring subscription revenue. |
| MRR | Monthly Recurring Revenue: recurring revenue normalised to a month. |
| ARPA | Average Revenue per Account: average revenue per customer account over a defined period. |
| CAC | Customer Acquisition Cost: cost of acquiring a customer. |
| LTV | Lifetime Value: expected economic value of a customer relationship over its lifetime. |
| Gross margin | Revenue minus direct cost of goods or services, divided by revenue. |
| Churn | Loss of customers or recurring revenue over a defined period. |
| Expansion revenue | Additional revenue from existing customers. |
| Land and expand | Enter through a narrow use case and grow into additional teams, modules or workflows. |
| Usage-based pricing | Pricing tied to measured consumption or activity. |
| Enterprise sales | Selling to organisations with complex stakeholders, procurement, security and deployment requirements. |
| Channel partner | A third party that helps distribute, implement or sell a product. |

## 7. Venture capital and fundraising

| Term | Meaning |
|---|---|
| Pre-seed | Early financing used to validate a problem, team, product direction and initial evidence. |
| Seed | Early institutional or angel financing used to build and validate a repeatable business. |
| Series A | A financing round typically associated with scaling a business model that has meaningful evidence of traction. |
| Runway | The time a company can operate before running out of available cash at its current burn rate. |
| Burn rate | The rate at which a company consumes cash over a period. |
| Valuation | The negotiated value assigned to a company in an investment transaction. |
| Pre-money valuation | Company valuation immediately before new investment. |
| Post-money valuation | Company valuation immediately after new investment. |
| Dilution | Reduction in an existing shareholder's ownership percentage when new shares are issued. |
| Equity | Ownership interest in a company. |
| SAFE | Simple Agreement for Future Equity: an instrument that may convert into equity under specified future conditions. |
| Convertible note | Debt that may convert into equity under agreed terms. |
| Cap table | Capitalisation table showing ownership and securities in a company. |
| Term sheet | Summary of proposed investment terms, usually subject to definitive agreements. |
| Use of funds | Explanation of how investment capital will be allocated to people, product, infrastructure and commercial milestones. |
| Milestone-based financing | Capital released or evaluated against defined progress milestones. |
| Strategic investor | Investor who may contribute industry access, distribution, expertise or partnerships in addition to capital. |
| Due diligence | Investigation of a company, its market, finances, technology, legal position and team before investment. |
| Investment thesis | The investor's rationale for why a company can produce an attractive outcome. |
| Venture-scale | Potential for a business to grow sufficiently large to fit venture capital return expectations; it is a hypothesis, not a synonym for ambition. |

## 8. Market sizing and evidence

| Term | Meaning |
|---|---|
| TAM | Total Addressable Market: total demand if the product served the full defined market. |
| SAM | Serviceable Available Market: the portion of TAM the product and business model can realistically serve. |
| SOM | Serviceable Obtainable Market: the portion the company could plausibly capture over a stated period. |
| Bottom-up sizing | Market estimation built from customer counts, usage and pricing assumptions. |
| Top-down sizing | Market estimation derived from broader market reports and narrowed through segmentation. |
| Account universe | A defined list or estimate of organisations matching the target customer profile. |
| Penetration | Share of a defined market or customer segment reached by the product. |
| Adoption | Uptake or active use of a product by a target population. |
| Willingness to pay | Evidence that customers are prepared to pay a stated amount for a solution. |
| Evidence hierarchy | Ranking evidence by reliability, such as paid usage, signed pilots, observed workflows, interviews and desk research. |
| Sensitivity analysis | Testing how a result changes when key assumptions vary. |
| Scenario analysis | Comparing coherent low, base and high cases under explicit assumptions. |

## 9. GAD-specific working vocabulary

| Term | Meaning in this repository |
|---|---|
| Product context | The structured information needed to understand a product, its requirements, artefacts, decisions and state. |
| Product graph | The connected representation of product entities and their relationships. |
| Industrial context graph | The wider graph connecting product context to suppliers, machines, processes, costs, production and quality. |
| Change propagation | Identifying which downstream artefacts, people, decisions and operations may be affected by a change. |
| Engineering handoff | Transfer of a controlled engineering package and its context to another person, team or organisation. |
| Capability graph | Structured representation of what suppliers, machines, teams and facilities can actually do. |
| Cost context | The assumptions and source data behind material, tooling, processing, labour, logistics and other cost estimates. |
| Evidence-backed decision | A decision linked to its assumptions, sources, alternatives, owner and approval. |
| Cross-company workspace | A controlled collaboration environment shared by selected organisations around a product or project. |
| Production feedback loop | The connection that brings actual production and quality outcomes back into product and engineering context. |
| GAD Context | Working label for shared product identity, requirements, decisions, evidence and history. |
| GAD Network | Working label for suppliers, organisations, capabilities and relationships. |
| GAD Operations | Working label for cost, capacity, schedules, production and quality context. |
| GAD Connect | Working label for APIs, integrations, events and data exchange. |

## 10. Terms that must not be conflated

- CAD is not PLM. CAD authors geometry; PLM governs product information and lifecycle processes.
- PLM is not ERP. PLM focuses on product lifecycle information; ERP supports broad business transactions and resources.
- ERP is not MES. ERP plans and manages enterprise resources; MES supports production execution.
- A digital thread is not automatically a digital twin.
- A mesh is not the same as a parametric CAD model.
- A PoC is not an MVP; an MVP is not product-market fit.
- TAM is not the revenue a startup will earn.
- A pilot is not necessarily a paying customer or proof of repeatable demand.
- An AI-generated recommendation is not an approved engineering decision.
- A platform vision is not evidence that a platform network effect already exists.

## 11. How to use this atlas

When a new term appears in GAD documents, check whether it already exists here; use one canonical term consistently; define acronyms at first use in investor-facing documents; distinguish current capability from future ambition; add domain-specific nuance where a generic definition could mislead; and link terms to relevant architecture or strategy documents.

This atlas is a living reference. Definitions should be refined as customer interviews, industrial experts and implementation partners reveal the actual vocabulary used in target workflows.
