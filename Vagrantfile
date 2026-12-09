
Vagrant.configure("2") do |config|

  config.vm.box = "debian/bookworm64"


  # SERVIDOR DNS
  # IP: 192.168.57.5
  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns"
    dns.vm.network "private_network", ip: "192.168.57.5"

    dns.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end
  end


  # SERVIDOR DE NEGOCIO (APACHE)
  # IP: 192.168.57.7

  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio"
    negocio.vm.network "private_network", ip: "192.168.57.7"

    negocio.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end
  end

  # SERVIDOR LDAP
  # IP: 192.168.57.8
  config.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap"
    ldap.vm.network "private_network", ip: "192.168.57.8"

    ldap.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end
  end

end
