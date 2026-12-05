---
title: "Token System (NPC Manager)"
excerpt: "A data-oriented Unreal Engine C++ & Blueprint plugin for coordinating NPCs and gameplay objects through dynamic token and task allocation."
layout: single
author_profile: true
classes: wide
categories:
  - Unreal Engine
  - Plugins
tags:
  - C++
  - Blueprint
  - AI
  - NPC Management
  - Combat Systems
---

## Overview

In game development, token systems are widely used to coordinate NPC behaviors by assigning them explicit jobs (tokens) rather than letting every agent act independently.
With **Token System (NPC Manager)**, I built a high-performance, generic framework that lets developers orchestrate any group of actors or objects through dynamic token and task distribution.

<img src="{{ '/assets/images/TokenSystem_Thumbnail.png' | relative_url }}" alt="Token System (NPC Manager)" style="margin: 1.5rem 0; width: 100%; height: auto;">

## Key Features

- **Full Blueprint & C++ Support:** Expose and extend core functionality seamlessly in either C++ or Blueprints.
- **Data-Oriented Architecture:** Built with a custom ECS-inspired architecture using Structure-of-Arrays (SoA) layouts for cache-friendly execution on hot paths.
- **Token & Task Distribution:** Assign tokens to define high-level roles and dispatch token-specific tasks to drive goals or update subscriber states.
- **Custom Scoring & Evaluation:** Define custom calculation logic for both tokens and tasks to fit your game's specific AI or gameplay rules.
- **Multi-Instance Token Ownership:** Allow subscribers to hold a configurable number of token instances simultaneously.
- **Exclusive Tokens (Temporary Jobs):** Assign exclusive tokens to subscribers to override normal behavior with high-priority, temporary jobs.
- **Source Subscriber Stealing:** Allow higher-priority sources to dynamically steal subscribers from other sources when demand shifts.
- **Runtime Customization:** Modify how tokens and tasks are evaluated and distributed—or adjust available instance counts—dynamically at runtime.
- **Data Asset & GameplayTag Driven:** Configure tokens and tasks via Data Assets for rapid iteration and integrate cleanly with existing systems using `GameplayTags`.

## Documentation

<a href="{{ '/assets/docs/TokenSystem_Documentation.pdf' | relative_url }}" class="btn btn--primary" target="_blank" rel="noopener">View / Download PDF Documentation</a>
