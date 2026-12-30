---
hide:
  - toc
title: hotio/nzbhydra2
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/theotherp/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag659" onclick="CopyToClipboard('tag659');return false;" class="tag-decoration">release</div><div id="tag5103" onclick="CopyToClipboard('tag5103');return false;" class="tag-decoration">release-19af9ec</div><div id="tag25826" onclick="CopyToClipboard('tag25826');return false;" class="tag-decoration">release-9.7.0</div><div id="tag30855" onclick="CopyToClipboard('tag30855');return false;" class="tag-decoration">release-v9</div><div id="tag31008" onclick="CopyToClipboard('tag31008');return false;" class="tag-decoration">release-v9.7</div><div id="tag18623" onclick="CopyToClipboard('tag18623');return false;" class="tag-decoration">release-v9.7.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/19af9ec9b58620b71017acb175b017653cd74356" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52729328666" target="_blank">2026-12-30 10:18:14</a></td></tr>
<tr><td><div id="tag29502" onclick="CopyToClipboard('tag29502');return false;" class="tag-decoration">testing</div><div id="tag18571" onclick="CopyToClipboard('tag18571');return false;" class="tag-decoration">testing-ba2f2a4</div><div id="tag5640" onclick="CopyToClipboard('tag5640');return false;" class="tag-decoration">testing-9.6.0</div><div id="tag21267" onclick="CopyToClipboard('tag21267');return false;" class="tag-decoration">testing-v9</div><div id="tag14194" onclick="CopyToClipboard('tag14194');return false;" class="tag-decoration">testing-v9.6</div><div id="tag32692" onclick="CopyToClipboard('tag32692');return false;" class="tag-decoration">testing-v9.6.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/ba2f2a4e0d2825a89a8f3748fe3c7af796b7c0ab" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52620275448" target="_blank">2026-12-29 21:44:05</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="nzbhydra2" \
        -p 5076:5076 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5076/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/nzbhydra2
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      nzbhydra2:
        container_name: nzbhydra2
        image: ghcr.io/hotio/nzbhydra2
        ports:
          - "5076:5076"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5076/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
