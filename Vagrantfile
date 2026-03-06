# -*- mode: ruby -*-
# vi: set ft=ruby :

require 'json'
require 'set'

# VM count
NODES = 5
# cables count
LINKS = 8
TOPOLOGY_FILE = 'topology.json'

# host
EXECUTABLE_SOURCE = './experiment_binary'
# VM
EXECUTABLE_DEST = '/usr/local/bin/experiment'

def load_or_generate_topology(file, nodes, links)
  if File.exist?(file)
    puts "Loading topology from #{file}"
    edges = JSON.parse(File.read(file))
    edges.map! { |e| e.map(&:to_i) }
    puts "Loaded #{edges.size} links."
    return edges
  else
    puts "Generating new random topology with #{links} links."
    edges = []
    links.times do
      a = rand(1..nodes)
      b = rand(1..nodes)
      while a == b
        b = rand(1..nodes)
      end
      edges << [a, b].sort
    end
    File.write(file, JSON.pretty_generate(edges))
    puts "Saved topology to #{TOPOLOGY_FILE}"
    edges
  end
end

edges = load_or_generate_topology(TOPOLOGY_FILE, NODES, LINKS)

puts "Topology (links):"
edges.each_with_index do |(a,b), idx|
  puts "  Link #{idx}: node#{a} <-> node#{b}"
end

Vagrant.configure("2") do |config|
  config.vm.box = "generic/alpine318"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  if !File.exist?(EXECUTABLE_SOURCE)
    puts "WARNING: Executable '#{EXECUTABLE_SOURCE}' not found. File provisioning will be skipped."
  end

  (1..NODES).each do |i|
    config.vm.define "node#{i}" do |node|
      node.vm.hostname = "node#{i}"

      node.vm.provider :libvirt do |libvirt|
        libvirt.memory = 256
        libvirt.cpus   = 1
      end

      edges.each_with_index do |(a,b), link_id|
        if a == i || b == i
          node.vm.network "private_network",
            ip: "10.0.#{link_id}.#{i}",
            netmask: "255.255.255.0",
            libvirt__network_name: "link_#{link_id}",
            libvirt__dhcp_enabled: false,
            libvirt__forward_mode: "veryisolated"
        end
      end

      if File.exist?(EXECUTABLE_SOURCE)
        node.vm.provision "file",
                          source: EXECUTABLE_SOURCE,
                          destination: "/tmp/experiment_binary"

        node.vm.provision "shell",
                          inline: "mv /tmp/experiment_binary #{EXECUTABLE_DEST} && chmod +x #{EXECUTABLE_DEST}",
                          run: "always"
      end
    end
  end
end
