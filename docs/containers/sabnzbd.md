---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag16743" onclick="CopyToClipboard('tag16743');return false;" class="tag-decoration">nightly</div><div id="tag22424" onclick="CopyToClipboard('tag22424');return false;" class="tag-decoration">nightly-307096f</div><div id="tag20539" onclick="CopyToClipboard('tag20539');return false;" class="tag-decoration">nightly-ca973075d96d99a84f0ef81cf51ac0b5852dbe14</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/307096f3bb7750bb9e614e0da874e774f88d5208" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48893162293" target="_blank">2026-12-11 22:53:56</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17430" onclick="CopyToClipboard('tag17430');return false;" class="tag-decoration">release</div><div id="tag26539" onclick="CopyToClipboard('tag26539');return false;" class="tag-decoration">release-5060524</div><div id="tag3385" onclick="CopyToClipboard('tag3385');return false;" class="tag-decoration">release-5.1.3</div><div id="tag7098" onclick="CopyToClipboard('tag7098');return false;" class="tag-decoration">release-v5</div><div id="tag20632" onclick="CopyToClipboard('tag20632');return false;" class="tag-decoration">release-v5.1</div><div id="tag10720" onclick="CopyToClipboard('tag10720');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5060524e7767f9f003b5ef89493ba5db6d942d09" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48893167285" target="_blank">2026-12-11 22:53:58</a></td></tr>
<tr><td><div id="tag15560" onclick="CopyToClipboard('tag15560');return false;" class="tag-decoration">testing</div><div id="tag14569" onclick="CopyToClipboard('tag14569');return false;" class="tag-decoration">testing-b63361c</div><div id="tag26126" onclick="CopyToClipboard('tag26126');return false;" class="tag-decoration">testing-5.2.0RC4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/b63361cf82d5697d72bb38511a28e0984d2ac03b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48893162863" target="_blank">2026-12-11 22:53:55</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
