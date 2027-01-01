---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag3040" onclick="CopyToClipboard('tag3040');return false;" class="tag-decoration">nightly</div><div id="tag23323" onclick="CopyToClipboard('tag23323');return false;" class="tag-decoration">nightly-c43e722</div><div id="tag2835" onclick="CopyToClipboard('tag2835');return false;" class="tag-decoration">nightly-f939752fffa15fc5e2489a96147bdaa3fee0348f</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/c43e72228283fb845acaf3e363990a9323b06c9e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/53117473283" target="_blank">2027-01-01 09:10:22</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag4666" onclick="CopyToClipboard('tag4666');return false;" class="tag-decoration">release</div><div id="tag8442" onclick="CopyToClipboard('tag8442');return false;" class="tag-decoration">release-7e4a531</div><div id="tag29346" onclick="CopyToClipboard('tag29346');return false;" class="tag-decoration">release-5.0.0</div><div id="tag28392" onclick="CopyToClipboard('tag28392');return false;" class="tag-decoration">release-v5</div><div id="tag23355" onclick="CopyToClipboard('tag23355');return false;" class="tag-decoration">release-v5.0</div><div id="tag5223" onclick="CopyToClipboard('tag5223');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/7e4a531d5e802b3b4d8ce157c7817092cc2e96eb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/52854678370" target="_blank">2026-12-30 22:38:23</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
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
