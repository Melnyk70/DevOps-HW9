Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  # VM A
  config.vm.define "vmA" do |vm|
    vm.vm.hostname = "vmA"
    vm.vm.network "private_network", ip: "172.16.0.10"
    vm.vm.network "private_network", ip: "192.168.100.10"
  end

  # VM B
  config.vm.define "vmB" do |vm|
    vm.vm.hostname = "vmB"
    vm.vm.network "private_network", ip: "192.168.101.10"
    vm.vm.network "private_network", ip: "192.168.100.11"
  end

  # VM C
  config.vm.define "vmC" do |vm|
    vm.vm.hostname = "vmC"
    vm.vm.network "private_network", ip: "192.168.100.12"
    vm.vm.network "private_network", ip: "192.168.102.10"
  end
end
