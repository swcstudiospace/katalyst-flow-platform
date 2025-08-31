# CLAUDE.md - XYFlow Pro Platform

## Platform Overview

The XYFlow Pro Platform is a comprehensive subscription and team management system that enables access to advanced React Flow and Svelte Flow examples, direct team contact, and professional flow diagram libraries. Built as an open-source platform, it demonstrates how to monetize open-source libraries through professional services and premium content within the autonogrammer ecosystem.

## Architecture & Technology Stack

### Core Technologies
- **Framework**: Next.js 14 with App Router and React Server Components
- **Backend**: Nhost (Backend-as-a-Service) for database and authentication
- **Database**: PostgreSQL with GraphQL API layer
- **Authentication**: Nhost Auth with JWT tokens and session management
- **Payments**: Stripe integration for subscriptions and billing
- **UI Framework**: shadcn/ui components with Radix UI primitives
- **Styling**: Tailwind CSS with custom design system
- **Package Manager**: pnpm for fast, efficient dependency management

### Infrastructure
```
pro-platform/
├── app/                     # Next.js App Router pages
├── components/              # React components and UI library
├── lib/                     # Utility functions and configurations
├── hooks/                   # Custom React hooks
├── types/                   # TypeScript type definitions
├── public/                  # Static assets and resources
├── nhost/                   # Nhost backend configuration
│   ├── nhost.toml          # Nhost service configuration
│   ├── migrations/         # Database migrations
│   └── functions/          # Serverless functions
└── docs/                   # Documentation and guides
```

### Key Services & Components

#### Subscription Management System
```typescript
// Core subscription handling
interface SubscriptionService {
  plans: SubscriptionPlan[];
  billing: StripeBillingIntegration;
  access: ContentAccessControl;
  teams: TeamManagement;
}

// Stripe integration for payments
class BillingService {
  async createSubscription(userId: string, planId: string): Promise<Subscription> {
    // Create Stripe subscription
    // Update user access permissions
    // Send confirmation notifications
  }

  async handleWebhook(event: StripeEvent): Promise<void> {
    // Process subscription updates
    // Sync billing status with database
    // Update user access levels
  }
}
```

#### Team Collaboration Features
```typescript
// Multi-user team management
interface TeamManagement {
  teams: Team[];
  members: TeamMember[];
  permissions: AccessPermissions;
  invitations: TeamInvitation[];
}

// Team access control
class TeamService {
  async addTeamMember(teamId: string, email: string, role: Role): Promise<void> {
    // Send invitation email
    // Create pending team membership
    // Configure access permissions
  }

  async removeTeamMember(teamId: string, userId: string): Promise<void> {
    // Revoke access permissions
    // Update subscription billing
    // Send notification to team admin
  }
}
```

### Autonogrammer Ecosystem Integration

#### Professional Services Hub Role
```yaml
Platform Role: "Professional Services & Premium Content Platform"
Integration Points:
  - Flow diagram components for WikiDocs interactive documentation
  - GitBook integration for professional documentation examples
  - Chatwoot integration for customer support and sales
  - GitHub private repository access for premium examples
  - Multi-tenant team collaboration features
```

#### Content Delivery System
```typescript
// Premium content access management
interface ContentDelivery {
  examples: PremiumExample[];
  downloads: CodeDownloads;
  documentation: ProfessionalDocs;
  support: DirectTeamAccess;
}

// GitHub integration for private examples
class PrivateRepositoryService {
  async getExamplesList(userToken: string): Promise<PremiumExample[]> {
    // Verify user subscription status
    // Fetch private repository contents
    // Filter examples based on access level
    // Return formatted example metadata
  }

  async downloadExample(exampleId: string, userId: string): Promise<DownloadPackage> {
    // Validate user permissions
    // Generate download package
    // Track usage analytics
    // Return downloadable code bundle
  }
}
```

## Core Features & Capabilities

### Subscription & Billing Management
```typescript
// Comprehensive subscription handling
interface SubscriptionFeatures {
  plans: {
    starter: BasicPlanFeatures;
    professional: ProPlanFeatures;
    enterprise: EnterprisePlanFeatures;
  };
  
  billing: {
    recurring: MonthlyAndAnnualBilling;
    upgrades: SeamlessPlanUpgrades;
    cancellation: SelfServiceCancellation;
    invoicing: AutomatedInvoiceGeneration;
  };
}

// Stripe webhook processing
class StripeWebhookHandler {
  async processEvent(event: Stripe.Event): Promise<void> {
    switch (event.type) {
      case 'customer.subscription.created':
        await this.handleSubscriptionCreated(event.data.object);
        break;
      case 'customer.subscription.updated':
        await this.handleSubscriptionUpdated(event.data.object);
        break;
      case 'customer.subscription.deleted':
        await this.handleSubscriptionCancelled(event.data.object);
        break;
      case 'invoice.payment_succeeded':
        await this.handlePaymentSuccess(event.data.object);
        break;
    }
  }
}
```

### Team Management & Collaboration
```typescript
// Advanced team features
interface TeamCollaboration {
  management: {
    teamCreation: "Admin can create and manage teams";
    memberInvitation: "Email-based team invitations";
    roleAssignment: "Granular role-based permissions";
    accessControl: "Content access based on subscription";
  };
  
  features: {
    sharedAccess: "Team-wide access to premium content";
    centralBilling: "Single subscription for entire team";
    adminDashboard: "Team usage and member management";
    supportChannel: "Direct access to XYFlow team";
  };
}
```

### Premium Content System
```typescript
// Professional example management
interface PremiumContent {
  examples: {
    advanced: AdvancedFlowExamples;
    enterprise: EnterprisePatterns;
    customization: CustomizationTemplates;
    performance: OptimizationTechniques;
  };
  
  access: {
    downloadLimits: SubscriptionBasedLimits;
    versionHistory: ExampleVersionTracking;
    updateNotifications: NewContentAlerts;
    supportDocumentation: ComprehensiveGuides;
  };
}

// Example categorization and filtering
class ExampleCatalog {
  async getFilteredExamples(
    userId: string, 
    filters: ExampleFilters
  ): Promise<PremiumExample[]> {
    const userSubscription = await this.getUserSubscription(userId);
    const availableExamples = await this.getExamplesByPlan(userSubscription.plan);
    
    return this.applyFilters(availableExamples, filters);
  }
}
```

### Customer Support Integration
```typescript
// Direct team access features
interface CustomerSupport {
  channels: {
    directEmail: "Priority email support";
    scheduledCalls: "Video consultation scheduling";
    slackChannel: "Private Slack workspace access";
    issueTracking: "Dedicated GitHub issue handling";
  };
  
  slaCommitments: {
    responseTime: "24-hour response guarantee";
    resolutionTime: "Priority issue resolution";
    consultationBooking: "Same-week consultation availability";
  };
}
```

## Development Environment

### Setup & Development Workflow
```bash
# Prerequisites: Node.js 18+, pnpm

# Clone and install
git clone https://github.com/xyflow/pro-platform.git
cd pro-platform
pnpm install

# Development environment
pnpm dev                    # Start Next.js development server
pnpm dev:nhost             # Start Nhost backend services
pnpm stripe:webhook        # Start Stripe webhook listener

# Build and deployment
pnpm build                 # Production build
pnpm start                 # Start production server
pnpm type-check           # TypeScript validation
pnpm lint                 # ESLint code quality check
```

### Configuration Management
```typescript
// Environment configuration
interface PlatformConfig {
  nextjs: {
    appRouter: "Next.js 14 App Router architecture";
    serverComponents: "React Server Components for performance";
    apiRoutes: "Server-side API endpoints";
  };
  
  nhost: {
    authentication: "JWT-based user authentication";
    database: "PostgreSQL with GraphQL API";
    storage: "File uploads and asset management";
    functions: "Serverless backend functions";
  };
  
  stripe: {
    subscriptions: "Recurring billing management";
    webhooks: "Real-time payment event processing";
    customerPortal: "Self-service account management";
  };
}
```

### Code Architecture Patterns
```typescript
// Modern React patterns
interface ComponentArchitecture {
  serverComponents: "Data fetching at component level";
  clientComponents: "Interactive UI with 'use client' directive";
  customHooks: "Reusable logic with React hooks";
  contextProviders: "Global state management";
}

// Example of server component data fetching
async function SubscriptionPage({ userId }: { userId: string }) {
  const subscription = await getSubscriptionByUserId(userId);
  const teamMembers = await getTeamMembers(subscription.teamId);
  
  return (
    <div className="subscription-dashboard">
      <SubscriptionDetails subscription={subscription} />
      <TeamManagement members={teamMembers} />
      <BillingHistory subscriptionId={subscription.id} />
    </div>
  );
}
```

## Integration Patterns

### Nhost Backend Integration
```typescript
// GraphQL client configuration
import { NhostProvider, NhostClient } from '@nhost/nextjs';

const nhost = new NhostClient({
  subdomain: process.env.NEXT_PUBLIC_NHOST_SUBDOMAIN,
  region: process.env.NEXT_PUBLIC_NHOST_REGION,
});

// Authentication and user management
export const useAuthUser = () => {
  const { user, isAuthenticated, isLoading } = useUserData();
  const { signOut } = useSignOut();
  
  return { user, isAuthenticated, isLoading, signOut };
};

// Database operations with GraphQL
export const useSubscriptionData = (userId: string) => {
  const { data, loading, error } = useSubscription(
    GET_USER_SUBSCRIPTION_SUBSCRIPTION,
    { variables: { userId } }
  );
  
  return { subscription: data?.subscription, loading, error };
};
```

### Stripe Payment Processing
```typescript
// Stripe service integration
class StripeService {
  private stripe: Stripe;
  
  constructor() {
    this.stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
  }
  
  async createSubscription(customerId: string, priceId: string) {
    return await this.stripe.subscriptions.create({
      customer: customerId,
      items: [{ price: priceId }],
      payment_behavior: 'default_incomplete',
      expand: ['latest_invoice.payment_intent'],
    });
  }
  
  async createCustomerPortalSession(customerId: string) {
    return await this.stripe.billingPortal.sessions.create({
      customer: customerId,
      return_url: `${process.env.NEXT_PUBLIC_BASE_URL}/dashboard`,
    });
  }
}
```

### GitHub API Integration
```typescript
// Private repository access management
class GitHubService {
  async getPrivateExamples(accessToken: string): Promise<Example[]> {
    const octokit = new Octokit({ auth: accessToken });
    
    const { data: repos } = await octokit.rest.repos.listForOrg({
      org: 'xyflow',
      type: 'private',
      per_page: 100,
    });
    
    return repos
      .filter(repo => repo.name.startsWith('pro-example-'))
      .map(repo => this.transformRepoToExample(repo));
  }
  
  async downloadExample(repoName: string, accessToken: string): Promise<Buffer> {
    const octokit = new Octokit({ auth: accessToken });
    
    const { data } = await octokit.rest.repos.downloadZipballArchive({
      owner: 'xyflow',
      repo: repoName,
    });
    
    return Buffer.from(data as ArrayBuffer);
  }
}
```

## Business Model & Monetization

### Subscription Tiers
```typescript
// Revenue model structure
interface SubscriptionTiers {
  starter: {
    price: "$29/month";
    features: [
      "Access to 20+ advanced examples",
      "Email support",
      "Download source code",
      "Basic documentation"
    ];
    teamSize: 1;
  };
  
  professional: {
    price: "$99/month";
    features: [
      "Access to 50+ professional examples", 
      "Priority email support",
      "Video consultation (1 hour/month)",
      "Advanced documentation",
      "Team collaboration (up to 5 members)"
    ];
    teamSize: 5;
  };
  
  enterprise: {
    price: "$299/month";
    features: [
      "Access to all examples and templates",
      "Dedicated support channel",
      "Custom consultation hours",
      "Priority feature requests",
      "Unlimited team members",
      "White-label licensing options"
    ];
    teamSize: "unlimited";
  };
}
```

### Open Source Funding Model
```typescript
// Sustainable open source development
interface FundingStrategy {
  approach: "Freemium model with premium services";
  
  freeOffering: {
    coreLibraries: "React Flow and Svelte Flow remain free";
    basicExamples: "Open source examples and documentation";
    communitySupport: "GitHub issues and discussions";
  };
  
  paidOffering: {
    advancedExamples: "Professional patterns and implementations";
    directSupport: "Priority support from core team";
    consultation: "Architecture and implementation guidance";
    customization: "Tailored solutions and integrations";
  };
  
  impact: {
    sustainability: "Funds continued development of core libraries";
    quality: "Professional examples raise overall ecosystem quality";
    support: "Dedicated support improves user experience";
    innovation: "Revenue enables R&D for new features";
  };
}
```

## Ecosystem Role

The XYFlow Pro Platform serves as the **Professional Services & Monetization Hub** in the autonogrammer ecosystem:

### Core Responsibilities
1. **Revenue Generation**: Sustainable funding for open source development
2. **Professional Services**: Expert consultation and implementation guidance
3. **Premium Content**: Advanced examples and professional patterns
4. **Team Collaboration**: Multi-user access and team management features
5. **Customer Success**: Direct support and success enablement

### Integration Benefits
```typescript
interface EcosystemIntegration {
  developmentTools: {
    wikidocs: "Interactive flow diagram documentation";
    gitbook: "Professional documentation examples";
    gitlab: "Private repository access for premium content";
  };
  
  customerSupport: {
    chatwoot: "Integrated customer support workflows";
    directAccess: "Priority support channel management";
    knowledgeBase: "Premium support documentation";
  };
  
  businessValue: {
    sustainability: "Funding model for open source development";
    quality: "Professional standards and best practices";
    growth: "Scalable team collaboration features";
    support: "Enterprise-grade customer success programs";
  };
}
```

## Advanced Features

### Analytics & Usage Tracking
```typescript
// User engagement and usage analytics
interface AnalyticsSystem {
  userMetrics: {
    downloadTracking: "Track example downloads and usage";
    engagementMetrics: "Measure user interaction patterns";
    conversionFunnels: "Analyze subscription conversion rates";
    churnAnalysis: "Identify and reduce customer churn";
  };
  
  contentMetrics: {
    popularExamples: "Most downloaded and viewed examples";
    searchPatterns: "User search and discovery behavior";
    feedbackAnalysis: "Customer feedback and satisfaction";
    usagePatterns: "Peak usage times and resource allocation";
  };
}
```

### Automated Customer Success
```typescript
// Proactive customer success management
class CustomerSuccessService {
  async trackUserOnboarding(userId: string): Promise<void> {
    // Monitor user progress through onboarding
    // Send targeted guidance and tips
    // Identify potential friction points
    // Trigger interventions when needed
  }
  
  async analyzeUsagePatterns(userId: string): Promise<UsageInsights> {
    // Analyze download and engagement patterns
    // Identify power users and advocates
    // Detect at-risk customers early
    // Recommend relevant examples and features
  }
}
```

## Security & Compliance

### Data Protection
- **User Privacy**: GDPR-compliant data handling and processing
- **Payment Security**: PCI DSS compliant payment processing via Stripe
- **Access Control**: Role-based permissions and secure authentication
- **Data Encryption**: End-to-end encryption for sensitive user data

### Subscription Management Security
- **Secure Billing**: Tokenized payment methods and secure storage
- **Access Validation**: Real-time subscription status verification
- **Audit Trails**: Complete billing and access history tracking
- **Fraud Prevention**: Automated fraud detection and prevention

This comprehensive Pro Platform demonstrates how to successfully monetize open source projects while providing exceptional value to professional developers and teams. It serves as both a revenue engine and a customer success platform within the autonogrammer ecosystem.