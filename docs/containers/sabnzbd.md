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
<tr><td><div id="tag25270" onclick="CopyToClipboard('tag25270');return false;" class="tag-decoration">nightly</div><div id="tag5112" onclick="CopyToClipboard('tag5112');return false;" class="tag-decoration">nightly-5be9b74</div><div id="tag25647" onclick="CopyToClipboard('tag25647');return false;" class="tag-decoration">nightly-9528f5a4f48fe454eda502b6a138863559fe3ee5</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/5be9b7476fffe0123623c7c22076c602160619f6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49925708046" target="_blank">2026-12-16 22:53:52</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10587" onclick="CopyToClipboard('tag10587');return false;" class="tag-decoration">release</div><div id="tag2081" onclick="CopyToClipboard('tag2081');return false;" class="tag-decoration">release-b5581f3</div><div id="tag16474" onclick="CopyToClipboard('tag16474');return false;" class="tag-decoration">release-5.2.0</div><div id="tag9133" onclick="CopyToClipboard('tag9133');return false;" class="tag-decoration">release-v5</div><div id="tag29003" onclick="CopyToClipboard('tag29003');return false;" class="tag-decoration">release-v5.2</div><div id="tag9139" onclick="CopyToClipboard('tag9139');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/b5581f3e1eef83da1b1089965564dd0b779423a4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49925724779" target="_blank">2026-12-16 22:53:57</a></td></tr>
<tr><td><div id="tag27538" onclick="CopyToClipboard('tag27538');return false;" class="tag-decoration">testing</div><div id="tag1936" onclick="CopyToClipboard('tag1936');return false;" class="tag-decoration">testing-2148388</div><div id="tag26723" onclick="CopyToClipboard('tag26723');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag20090" onclick="CopyToClipboard('tag20090');return false;" class="tag-decoration">testing-v5</div><div id="tag8451" onclick="CopyToClipboard('tag8451');return false;" class="tag-decoration">testing-v5.2</div><div id="tag4577" onclick="CopyToClipboard('tag4577');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/214838897deaddc9e199d4ed6c88b707eb54dc7f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49925715214" target="_blank">2026-12-16 22:53:54</a></td></tr>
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
