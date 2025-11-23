import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Shield, Lock, BarChart3, Award, GitBranch, Users, ArrowRight, CheckCircle2 } from "lucide-react";
import { useNavigate } from "react-router-dom";
import heroImage from "@/assets/hero-image.jpg";

const Index = () => {
  const navigate = useNavigate();

  const features = [
    {
      icon: Lock,
      title: "Immutable Contribution Tracker",
      description: "Cryptographically locked records prevent tampering. Every contribution is timestamped and permanently logged.",
    },
    {
      icon: BarChart3,
      title: "Transparent Credit Map",
      description: "Visual breakdown of who did what, when. Weekly impact reports eliminate ambiguity.",
    }
    {
      icon: Award,
      title: "IRX Score System",
      description: "Unbiased performance ratings based on verified data, peer input, and output quality.",
    },
    {
      icon: GitBranch,
      title: "Auto Recognition",
      description: "Replace manual self-appraisals with auto-generated achievement summaries.",
    },
  ];

  const problems = [
    "Credit stealing creates toxic office politics",
    "Genuine contributions go unnoticed or claimed by others",
    "Performance reviews rely on bias instead of data",
    "Employees lack proof to defend their work during appraisals",
  ];

  return (
    <div className="min-h-screen bg-background">
      {/* Navigation */}
      <nav className="border-b bg-card/50 backdrop-blur-sm sticky top-0 z-50">
        <div className="container mx-auto px-4 py-4 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <Shield className="h-8 w-8 text-primary" />
            <h1 className="text-2xl font-bold">ProofPulse</h1>
          </div>
          <Button onClick={() => navigate("/auth")} size="lg">
            Get Started
            <ArrowRight className="ml-2 h-4 w-4" />
          </Button>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="relative overflow-hidden">
        <div className="absolute inset-0 bg-gradient-to-b from-primary/10 via-primary/5 to-transparent" />
        <div className="container mx-auto px-4 py-20 relative">
          <div className="grid lg:grid-cols-2 gap-12 items-center">
            <div className="space-y-6">
              <div className="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary/10 border border-primary/20">
                <Shield className="h-4 w-4 text-primary" />
                <span className="text-sm font-medium">Workplace Transparency Engine</span>
              </div>
              <h1 className="text-5xl md:text-6xl font-bold leading-tight">
                End Credit Stealing.
                <span className="text-primary block mt-2">Start Fair Recognition.</span>
              </h1>
              <p className="text-xl text-muted-foreground">
                ProofPulse captures every contribution, protects idea ownership, and ensures unbiased evaluations using data, not feelings.
              </p>
              <div className="flex gap-4">
                <Button onClick={() => navigate("/auth")} size="lg" className="group">
                  Start Free Trial
                  <ArrowRight className="ml-2 h-4 w-4 group-hover:translate-x-1 transition-transform" />
                </Button>
                <Button onClick={() => navigate("/auth")} variant="outline" size="lg">
                  View Demo
                </Button>
              </div>
            </div>
            <div className="relative">
              <div className="absolute inset-0 bg-gradient-to-tr from-primary/20 to-transparent rounded-2xl" />
              <img
                src={heroImage}
                alt="ProofPulse Dashboard"
                className="rounded-2xl shadow-2xl w-full"
              />
            </div>
          </div>
        </div>
      </section>

      {/* Problem Section */}
      <section className="py-20 bg-muted/50">
        <div className="container mx-auto px-4">
          <div className="text-center mb-12">
            <h2 className="text-3xl md:text-4xl font-bold mb-4">The Silent Culture Killer</h2>
            <p className="text-xl text-muted-foreground max-w-2xl mx-auto">
              In the absence of data, loud voices overshadow real work
            </p>
          </div>
          <div className="grid md:grid-cols-2 gap-6 max-w-4xl mx-auto">
            {problems.map((problem, index) => (
              <Card key={index} className="border-2">
                <CardContent className="p-6 flex items-start gap-4">
                  <div className="flex-shrink-0 w-8 h-8 rounded-full bg-destructive/10 flex items-center justify-center">
                    <span className="text-destructive font-bold">!</span>
                  </div>
                  <p className="text-foreground">{problem}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Features Section */}
      <section className="py-20">
        <div className="container mx-auto px-4">
          <div className="text-center mb-12">
            <h2 className="text-3xl md:text-4xl font-bold mb-4">Built on Trust & Transparency</h2>
            <p className="text-xl text-muted-foreground max-w-2xl mx-auto">
              Every feature designed to eliminate bias and ensure fairness
            </p>
          </div>
          <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            {features.map((feature, index) => (
              <Card key={index} className="border-2 hover:shadow-lg transition-all hover:-translate-y-1">
                <CardContent className="p-6 space-y-4">
                  <div className="w-12 h-12 rounded-lg bg-primary/10 flex items-center justify-center">
                    <feature.icon className="h-6 w-6 text-primary" />
                  </div>
                  <h3 className="text-xl font-bold">{feature.title}</h3>
                  <p className="text-muted-foreground">{feature.description}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* CTA Section */}
      <section className="py-20 bg-gradient-to-r from-primary to-primary-glow text-primary-foreground">
        <div className="container mx-auto px-4 text-center">
          <h2 className="text-4xl md:text-5xl font-bold mb-6">
            Build Workplaces Where Recognition is Earned, Not Taken
          </h2>
          <p className="text-xl mb-8 opacity-90 max-w-2xl mx-auto">
            Join companies making fairness part of their digital foundation
          </p>
          <Button onClick={() => navigate("/auth")} size="lg" variant="secondary" className="group">
            Get Started Now
            <ArrowRight className="ml-2 h-4 w-4 group-hover:translate-x-1 transition-transform" />
          </Button>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t py-12">
        <div className="container mx-auto px-4">
          <div className="flex flex-col md:flex-row justify-between items-center gap-6">
            <div className="flex items-center gap-3">
              <Shield className="h-6 w-6 text-primary" />
              <span className="font-bold text-xl">ProofPulse</span>
            </div>
            <div className="text-center md:text-right text-muted-foreground">
              <p>© 2024 ProofPulse by GLAdiators</p>
              <p className="text-sm mt-1">Building transparent workplaces</p>
            </div>
          </div>
        </div>
      </footer>
    </div>
  );
};

export default Index;
