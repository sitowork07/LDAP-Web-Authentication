# Three-node lab: DNS, an Apache "business" server and an OpenLDAP directory.
# Directory base DN: dc=blas,dc=test
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 1
  end

  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.blas.test"
    dns.vm.network "private_network", ip: "192.168.57.5"
  end

  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio.blas.test"
    negocio.vm.network "private_network", ip: "192.168.57.7"
    negocio.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y apache2
    SHELL
  end

  config.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap.blas.test"
    ldap.vm.network "private_network", ip: "192.168.57.8"
  end
end