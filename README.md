[Index (1).tsx](https://github.com/user-attachments/files/25670073/Index.1.tsx)
import Header from "@/components/Header";
import HeroSection from "@/components/HeroSection";
import ValuePillars from "@/components/ValuePillars";
import InfoproductsPreview from "@/components/InfoproductsPreview";
import ConsultoriaSection from "@/components/ConsultoriaSection";
import TeacherSection from "@/components/TeacherSection";

import SocialProof from "@/components/SocialProof";
import PricingSection from "@/components/PricingSection";
import FaqSection from "@/components/FaqSection";
import EmailCapture from "@/components/EmailCapture";
import Footer from "@/components/Footer";
import WhatsAppButton from "@/components/WhatsAppButton";

const Index = () => {
  return (
    <div className="min-h-screen">
      <Header />
      <main>
        <HeroSection />
        <ValuePillars />
        <InfoproductsPreview />
        <ConsultoriaSection />
        <TeacherSection />
        
        <SocialProof />
        <PricingSection />
        <FaqSection />
        <EmailCapture />
      </main>
      <Footer />
      <WhatsAppButton />
    </div>
  );
};

export default Index;
